# Casting time anchors / 推算时间锚

Each line in `cast-anchors.jsonl` is one official numbered casting record, appended (never rewritten) with a GitHub commit timestamp as an independent time anchor.

`cast-anchors.jsonl` 每行是一条官方编号推算记录，只追加、不回改，由 GitHub commit 时间提供独立第三方时间锚。

## Record format / 记录格式

```json
{
  "engineVersion": "meihua-compass-lunar-1.0",
  "method": "compass",
  "castInput": {
    "castAtUTC": "2026-12-29T19:20:00.000Z",
    "direction": "E",
    "branchIndex": 7,
    "intent": "settle",
    "heartNumber": 37
  },
  "cardCode": "Y01",
  "serialNo": "S-261229-XXXXXX",
  "castKey": "compass-E-7-settle-37-...",
  "castHash": "16 HEX CHARS"
}
```

`castHash` = first 16 uppercase hex chars of `SHA-256(engineVersion|method|castAtUTC|direction|branchIndex|intent|heartNumber|cardCode|serialNo)`.

No question text, email, order number, name or user ID is ever stored here.

不存储所问原文、邮箱、订单号、姓名或用户 ID。

`S-` serials are numbered casting certificates issued by the one-click "Enter the registry" action on
`https://forerui.com/compass`. They certify a casting from five inputs and its public time anchor; they are
distinct from the paid numbered hand-drawn seal editions (`F-` / `C-`), which are registered separately in
the FORÊ seal registry after purchase.

`S-` 编号来自 `https://forerui.com/compass` 的「一键入册」，证明五项起卦输入与该次推算的公开时间锚；
与付款后单独入册的编号手绘福文版（`F-` / `C-`）区分，不混为一类。

## Verify / 验真

- Certificate: `https://forerui.com/seal/<serialNo>`
- Recompute: `https://forerui.com/registry/verify`

The full working (upper/lower trigram sums, moving line, main/mutual/changed hexagrams, body/using elements, season strength, seal index) is recomputed from the five inputs, not stored as an unverifiable claim.

完整算稿（上/下卦和、动爻、本/互/变卦、体用五行、月令旺衰、福文定位）均由五项输入确定性重算，而非不可核验的口头表述。

See [../LICENSE-BOUNDARY.md](../LICENSE-BOUNDARY.md) for what is licensed and what is reserved.
