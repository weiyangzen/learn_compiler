# Research: sources/llvm-project/clang/include/clang/Basic/TargetInfo.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TargetInfo.h`
- Purpose: declares the central `clang::TargetInfo` abstraction plus `TransferrableTargetInfo`, exposing target ABI, type layout, calling convention, feature, asm-constraint, OpenCL, CPU, multiversioning, and platform capability queries.
- Important symbols/configuration: `ParsedTargetAttr`, `FloatModeKind`, large `TransferrableTargetInfo` layout state, `TargetInfo::BuiltinVaListKind`, `ConstraintInfo`, `BranchProtectionInfo`, and many virtual hooks such as `getTargetDefines`, `getBuiltinVaListKind`, `validateAsmConstraint`, `setCPU`, `setABI`, `handleTargetFeatures`, `validateTarget`, and OpenCL helpers.
- Dependencies/integration: depends broadly on Clang basic headers, LLVM ADTs, `llvm::Triple`, `VersionTuple`, and IR integer limits; it is the main contract implemented by target-specific subclasses and consulted across parsing, Sema, AST layout, predefines, and CodeGen.
- Risks/study notes: this is ABI-critical state with many coupled booleans and widths; defaults are intentionally conservative but easy to misuse, and adding target features often requires coordinating layout, builtin availability, mangling, diagnostics, and backend feature propagation together.
