# Research: sources/llvm-project/llvm/lib/CodeGen/TypePromotion.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TypePromotion.cpp`
- Purpose: promotes narrow integer IR trees (`< 32-bit` or otherwise illegal integer widths) to a wider target-legal type before legalization, mainly to avoid redundant masking/extends around unsigned range checks and similar patterns.
- Key symbols/config: `TypePromotionImpl` drives legality/profitability discovery; `IRPromoter` performs mutation; hidden flag `disable-type-promotion`; promotion starts from unsigned `icmp`s and some loop `zext(phi)` patterns.
- Important mechanics: classifies nodes into `Sources` (args, loads, zeroext returns, truncs), `Sinks` (stores, returns, zexts, switches, signed/width-sensitive `icmp`, calls), inserts `zext`s at sources, mutates interior instructions to `ExtTy`, rewrites some `trunc`s into `and` masks, then inserts truncs back at sinks and cleans redundant casts.
- Dependencies/integration: depends on `TargetLowering`, `TargetTransformInfo`, `LoopInfo`, `TargetPassConfig`, and `DataLayout`; only triggers when target legalization says the source type would be integer-promoted and `zext` is not worse than `sext`.
- Risks/study notes: legality is intentionally narrow; sign-producing ops are excluded, and “safe wrap” support is limited to specific `add/sub` + unsigned-`icmp` constant forms; `AllVisited` makes failed exploration sticky within a run; study `isSafeWrap`, `TryToPromote`, and `IRPromoter::Mutate` to understand both proof strategy and mutation order.
