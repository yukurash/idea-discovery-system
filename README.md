# idea-discovery-system

AIで「売れるアプリ・サービスのアイデア」を発掘するためのスキル＋
サブエージェント一式。動画「AIを使った売れるアイデア発掘法」の手法を、
Anthropic 公式の Agent Skills / Sub-agents 規約に沿って再現したもの。

## 設計思想

アイデア = 要素の掛け算。そして肝は **片方の軸を必ず「自分ごと
（自分の行動・経験）」にする** こと。他人事の組み合わせは需要を
判断できず刺さらないため、自分の文脈を必ず1本入れる。

## 役割分担（公式準拠）

- **対話・逐次処理・人間の選別** → Skill で実装
  （段階的開示で必要な時だけ読み込む。人間との往復が前提のフェーズに向く）
- **並列・隔離が効く処理** → Sub-agent で実装
  （独自コンテキストで副タスクを処理し、要約だけ返す）

この手法は人間の選別が主軸なので大半は Skill。Sub-agent は
「切り口の並列展開」と「競合リサーチ」の2箇所だけに限定投入している。

## 構成

```
idea-discovery-system/
└── .claude/
    ├── agents/
    │   ├── matrix-angle-runner.md  … 切り口を並列展開する並列ワーカー
    │   └── market-scout.md         … 競合・需要リサーチ（検索隔離）
    └── skills/
        ├── idea-prospector/        … 司令塔（全体フローと哲学・自分ごと制約）
        │   ├── SKILL.md
        │   └── references/
        │       ├── axis-selection.md   … 自分ごと軸の確定
        │       └── idea-screening.md   … 選別と要件定義への深掘り
        ├── behavior-inventory/     … 行動棚卸し（自己分析インタビュー）
        │   └── SKILL.md
        ├── idea-matrix/            … 掛け算マトリックス・エンジン（中核）
        │   ├── SKILL.md
        │   └── references/
        │       └── angle-library.md    … 切り口カタログ
        └── demand-validator/       … 需要検証（完成画像＋ウェイトリスト）
            ├── SKILL.md
            └── references/
                └── image-prompt-template.md  … 画像生成プロンプト雛形
```

## フローと人間チェックポイント

```
idea-prospector（司令塔）
  ├─1 behavior-inventory ──── 〔人間〕質問に答える
  ├─2 軸選定 ──────────────── 〔人間〕1行動に絞る ★必須:自分ごと
  ├─3 idea-matrix
  │     └ matrix-angle-runner ×N（並列）
  │                       ──── 〔人間〕"これいいな"を選別 ★中核
  ├─4 アイデア深掘り → 要件定義
  ├─5 demand-validator
  │     └ market-scout（競合リサーチ・隔離）
  │                       ──── 〔人間〕SNSで検証
  └─6 → team-leader へ受け渡し（検証通過時のみ）
```

★の3点が人間必須。ここはサブエージェントに渡さず、必ずユーザーと
対話する。

## 既存スキルとの接続

このシステムは「企画・発掘」のフロント側。検証を通った要件定義を
`team-leader` スキル（architect / designer / coder / security /
reviewer / tester / docs を束ねる）に渡すと、そのまま実装まで
繋がる。発掘 → 検証 → 実装が一本のファネルになる。

## インストール

このリポジトリ自体が `.claude/` 直下に Skills と Sub-agents を
配置した構成になっている。使い方は2通り。

### プロジェクトに導入する
このリポジトリの `.claude/` をそのまま自分のプロジェクトのリポジトリ
直下にコピー（または `git clone` 後にサブツリーとして取り込む）。
Claude Code がプロジェクト内の `.claude/skills/`・`.claude/agents/`
を自動的に読み込む。

### ユーザーレベルで導入する
`.claude/skills/*` の各フォルダをユーザーのスキルディレクトリへ、
`.claude/agents/*.md` をユーザーレベルの agents ディレクトリへ
コピーすれば、どのプロジェクトからでも使える。
参照ファイル（`references/`）はスキルフォルダごとコピーすれば
段階的開示で自動的に読まれる。

## 採用した公式の作法

- **description は「何を＋いつ」を両方記述**し、やや押し気味に書いて
  発火漏れを防ぐ
- **段階的開示**：SKILL.md 本体は薄く保ち、細部は `references/` に分割
- **rigid な ALL-CAPS ルールを避け**、ルール＋理由を書いて
  想定外ケースへ一般化させる（例：自分ごと制約は理由ごと明記）
- **plan → validate → execute** のチェックリスト（idea-matrix）
- **Sub-agent は1ゴール／1入出力／受け渡しルールを明記、ツールは
  最小権限**（matrix-angle-runner は Read のみ、market-scout は
  検索系のみ）

## License

[MIT](./LICENSE)
