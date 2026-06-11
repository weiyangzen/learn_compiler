# Research: sources/llvm-project/llvm/include/llvm/Target/TargetMacroFusion.td

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetMacroFusion.td`
- Purpose: TableGen schema for describing macro-fusion legality/predicates, later consumed by `MacroFusionPredicatorEmitter`.
- Important symbols: `FusionPredicate` hierarchy (`FirstFusionPredicate`, `SecondFusionPredicate`, `BothFusionPredicate`), register relation helpers (`TieReg`, `FirstInstHasSameReg`, `SecondInstHasSameReg`), wildcard/one-use helpers, and fusion definitions `Fusion`, `SimpleFusion`, `SingleFusion`.
- Dependencies: depends on TableGen concepts like `MCInstPredicate`, `SubtargetFeature`, `Instruction`, and generated C++ having access to `TII`, `STI`, `MRI`, `FirstMI`, `SecondMI`.
- Integration role: lets a target declare fusion patterns as subtarget features, including opcode predicates plus register-tying and commutation behavior, without hand-writing predicator code.
- Risks/study notes: semantics are partly in comments and partly in the emitter backend, so the `.td` file alone is not the full contract. `SimpleFusion` bakes in a specific sequence of checks, especially operand 0/1 conventions; targets with unusual operand layouts may need custom `Fusion` definitions instead.
