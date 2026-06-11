# Research: sources/llvm-project/clang/lib/Basic/Targets/RISCV.cpp

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/RISCV.cpp`
Implements RISC-V register tables, asm constraints, predefined macros from `ISAInfo`, builtin shard registration for RVV/SiFive/Andes/core, feature-map initialization via `llvm::RISCVISAInfo`, vscale computation, feature handling, target-attribute parsing, FMV priority, calling-convention checks, and CPU/global-register validation. Important symbols are `getTargetDefines`, `getTargetBuiltins`, `initFeatureMap`, `handleTargetFeatures`, `parseTargetAttr`, and `validateGlobalRegisterVariable`; it depends heavily on `RISCVISAInfo` as the authoritative parser/normalizer. Risks: `arch=` handling can intentionally override CPU-derived features, many frontend macros are synthesized from parsed extension versions, and ABI/extension invalid combinations are manually guarded in only a few places.
