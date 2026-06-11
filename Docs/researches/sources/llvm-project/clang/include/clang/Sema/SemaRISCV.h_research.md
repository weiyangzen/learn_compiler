# Research: sources/llvm-project/clang/include/clang/Sema/SemaRISCV.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaRISCV.h`
RISC-V target-sema facade for builtin checking, RVV type gating, interrupt attributes, alias validation, and target-clones/version attribute normalization. Important symbols are `CheckLMUL`, `CheckBuiltinFunctionCall`, `checkRVVTypeSupport`, `isValidRVVBitcast`, `handleInterruptAttr`, `isAliasValid`, `isValidFMVExtension`, the builtin-enable flags (`DeclareRVVBuiltins`, `DeclareSiFiveVectorBuiltins`, `DeclareAndesVectorBuiltins`), and the owned `IntrinsicManager` plus factory `CreateRISCVIntrinsicManager`. It depends on `TargetInfo`, `CallExpr`, `QualType`, `ParsedAttr`, and `llvm::StringMap<bool>` feature maps; integration is target-specific validation layered over generic Sema plus an intrinsic manager subsystem. Risks center on feature-string correctness and vendor-extension fragmentation, because builtin legality depends on both type shape and active ISA feature map.
