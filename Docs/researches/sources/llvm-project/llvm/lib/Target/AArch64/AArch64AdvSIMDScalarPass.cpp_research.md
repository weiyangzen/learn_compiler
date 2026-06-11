# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64AdvSIMDScalarPass.cpp

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64AdvSIMDScalarPass.cpp`
- Purpose: machine-function pass that rewrites selected GPR-based 64-bit scalar ops to AdvSIMD scalar equivalents when that should reduce or not increase GPR/FPR cross-class copies.
- Important symbols/configuration: hidden `TransformAll` forces conversion for testing; `STATISTIC`s track scalarized instructions and copy churn; `getTransformOpcode` currently maps a small opcode set (`ADDXrr`, `SUBXrr`, `ANDXrr`, `EORXrr`, `ORRXrr`) to SIMD scalar forms; `getSrcFromCopy` recognizes cross-class copy patterns (`FMOV*`, `UMOVvi64`, `COPY` with FPR/GPR classes); `isProfitableToTransform` estimates removable vs new copies using local SSA use/def inspection; `transformInstruction` reuses original FPR sources when possible, inserts FPR64 virtuals/copies otherwise, emits the SIMD opcode, then copies result back to GPR.
- Dependencies: depends on AArch64 opcode/register-class definitions, `AArch64InstrInfo`, `AArch64RegisterInfo`, machine SSA/register info, and pass/statistics/debug support.
- Integration role: a local machine-IR profitability transform that trades instruction class for fewer cross-bank copies, without CFG changes.
- Risks: heuristic is intentionally local and approximate, not graph/global-cost based; it assumes SSA single-def properties when inspecting defining instructions; destination still gets copied back to GPR in the general case, so benefits depend on neighboring copy/transform opportunities.
- Study notes: the best reading path is `isTransformable` -> `isProfitableToTransform` -> `transformInstruction`; the long header comment explains the more ambitious graph-based approach that is not yet implemented.
