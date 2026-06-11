# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedFalkorDetails.td

Source group: `group-006414-eaf3aed2c368`
Grouped report: `Docs/researches/groups/group-006414-eaf3aed2c368_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedFalkorDetails.td`
- Purpose: detailed Falkor scheduling database mapping instruction forms to resource mixes, latencies, forwarding rules, and predicate-sensitive variants.
- Important symbols/configuration: the `FalkorWr_*` naming scheme is the core abstraction; names encode micro-op/resource composition and latency, e.g. counts on `X/Y/Z/LD/ST/SD/VX/VY/VSD/GTOV/VTOG` plus total cycles. The file defines 0-, 1-, 2-, up to 12-micro-op templates.
- Important symbols/configuration: forwarding is modeled with `FalkorReadIMA32`, `FalkorReadIMA64`, `FalkorReadVMA`, `FalkorReadFMA32`, `FalkorReadFMA64`, `FalkorReadIncLd`, and `FalkorReadIncSt`. Predicate-sensitive variants include `FalkorImmZPred`, `FalkorOp1ZrReg`, `FalkorShiftExtFastPred`, and write variants like `FalkorWr_FMOV`, `FalkorWr_MOVZ`, `FalkorWr_ADDSUBsx`, `FalkorWr_LDRro`.
- Dependencies: consumes the resource types from `AArch64SchedFalkor.td` and shared AArch64 instruction names/regexes; relies on helper logic such as `TII->isFalkorShiftExtFast(*MI)` and on TableGen scheduler constructs like `SchedWriteVariant`, `WriteSequence`, `ReadDefault`.
- Integration role: this is the actual Falkor scheduler implementation. It covers scalar integer ops, SIMD integer/FP ops, loads/stores including post-indexed forms, branches, crypto, FP conversions, atomics/system instructions, and move/address materialization sequences.
- Risks: the file is regex-heavy and extremely broad, so overlap and coverage maintenance are difficult; several `FIXME` comments admit conservative modeling for some `_POST` store forms; many encodings distinguish fast shift/extend addressing from generic cases, so predicate behavior materially changes schedule quality.
- Study notes: start with the naming convention comment at the top, then study the reusable `FalkorWr_*` bricks, then the forwarding/predicate section, then `InstRW` by domain. The detail file uses composition aggressively, so understanding a handful of resource templates unlocks most of the later mappings.
