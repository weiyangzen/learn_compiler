# Research: sources/llvm-project/clang/lib/CodeGen/Targets/VE.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/VE.cpp`
- Purpose: customizes VE ABI for complex types, integer extension, and variadic/prototype-less call behavior.
- Important symbols: `VEABIInfo` returns/passes all complex types directly and sign/zero-extends sub-64-bit integers; `VETargetCodeGenInfo::isNoProtoCallVariadic()` always returns `true`.
- Dependencies: `DefaultABIInfo`, `CGFunctionInfo`, `TargetCodeGenInfo`.
- Integration role: selected by `createVETargetCodeGenInfo()` to affect call lowering and old-style/variadic argument duplication semantics required by the VE ABI.
- Risks: the unconditional `isNoProtoCallVariadic()` override means prototype-less and variadic calls are treated specially for every call site; any mismatch with backend expectations would affect all such calls.
- Study notes: this is intentionally minimal; compare against `DefaultABIInfo` to see what VE chooses not to override.
