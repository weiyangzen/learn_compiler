# Research: sources/llvm-project/clang/lib/Sema/SemaSPIRV.cpp

Source group: `group-004978-495ffb3b2b60`
Grouped report: `Docs/researches/groups/group-004978-495ffb3b2b60_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaSPIRV.cpp`
- Purpose: SPIR-V-specific builtin semantic checks, mostly target gating, argument type validation, result-type adjustment, and explicit generic-pointer address space casting.
- Important symbols/configuration: `CheckSPIRVBuiltinFunctionCall` dispatches per builtin; `CheckAllArgsHaveSameType` and `CheckAllArgTypesAreCorrect` are shared validators; `CheckFloatOrHalfRepresentation` / `CheckFloatOrHalfScalarRepresentation` constrain floating forms; `processConstant32BitIntArgument` evaluates literal enum-like builtin args; `checkGenericCastToPtr` validates a generic pointer plus storage-class constant and rewrites the call result type to the appropriate SYCL/OpenCL address space.
- Dependencies: Uses `TargetInfo` arch checks against `spirv`, `spirv32`, `spirv64`; relies on generic Sema conversions and diagnostics; address space mapping depends on language mode (`LangOpts.OpenCL`, `LangOpts.isSYCL()`).
- Integration role: This is a narrow frontend validation layer for SPIR-V builtins that are otherwise exposed as normal calls. It adjusts AST types for builtins like `distance`, `length`, `reflect`, subgroup shuffles, and explicit pointer casts so later stages see the correct semantic type.
- Risks: Builtin coverage is selective and manual. Some math builtins only check “vector-ness” or floating representation, not dimensionality or stronger shape constraints. `checkGenericCastToPtr` hardcodes a tiny subset of storage classes and rewrites pointee qualifiers/address spaces directly, so future SPIR-V storage classes require explicit updates.
- Study notes: The most ABI-relevant path is `generic_cast_to_ptr_explicit`: it converts arg 0 with default lvalue/array/function conversions, requires a generic pointer, parses arg 1 as a constant 32-bit storage class, and synthesizes a new pointer result type in the destination address space while preserving other qualifiers.
