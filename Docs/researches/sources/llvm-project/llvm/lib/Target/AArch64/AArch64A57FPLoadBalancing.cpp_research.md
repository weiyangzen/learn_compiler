# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64A57FPLoadBalancing.cpp

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64A57FPLoadBalancing.cpp`
- Purpose: machine-function pass for Cortex-A57 that re-colors FP multiply / multiply-accumulate chains onto odd/even scalar FP registers to balance execution-unit usage.
- Important symbols/configuration: hidden CLI knobs `TransformAll` and `OverrideBalance` alter behavior for testing; `Chain` models linked MUL/MLA sequences with start/last/kill markers, preferred parity, and fixup requirements; `scanInstruction` builds active chains from `FMUL*`/`FMA*`-family opcodes; `EquivalenceClasses<Chain*>` groups overlapping chains; `colorChainSet` greedily assigns parity based on chain size, fixup cost, and running block parity; `scavengeRegister` uses `LiveRegUnits` and `RegisterClassInfo` to find an available even/odd register; `colorChain` rewrites defs/uses through substitution maps.
- Dependencies: relies on AArch64 instruction encodings/opcodes, `AArch64Subtarget::balanceFPOps()`, machine register info, register scavenging/liveness utilities, and pass/debug infrastructure.
- Integration role: target-specific scheduling/register-rewrite optimization after register allocation, attempting to improve FP throughput without changing CFG.
- Risks: algorithm intentionally approximates interference and ignores some dependency structure; it only chains MLAs when the accumulator operand is marked `kill`; recoloring is abandoned if no suitable scavenged register exists; chains requiring end fixups are conservatively kept in preferred color.
- Study notes: this file is algorithm-heavy; understand it in phases: chain discovery, overlap grouping, parity decision, then physical-register rewrite.
