# Research: sources/llvm-project/flang/include/flang/Support/Fortran.h

## Purpose
Collects common Fortran language concepts and enums shared across parser, semantics, evaluation, lowering, and runtime-facing code.

## Important APIs/Data Structures
Defines helpers and enums for numeric type categories, import kinds, type parameter attributes, numeric/logical/relational operators, intent, I/O specifier kinds, labels, CUDA subprogram/data attributes, OpenACC device types, OpenMP dependence and memory-order kinds, IgnoreTKR flags, name length, blank common object name, and external assembly naming.

## Control Flow
Inline control flow is minimal: `IsNumericTypeCategory` tests type categories and `GetExternalAssemblyName` optionally appends an underscore. Other APIs are declarations for formatting and CUDA compatibility.

## Dependencies
Depends on `flang/Common/Fortran-consts.h`, enum sets, idioms, and standard string/optional types.

## Integration Points
Used throughout Flang to avoid duplicating language constants and enum definitions. Semantics, evaluate, frontend, CUDA/OpenACC/OpenMP handling, and codegen options all reference these declarations.

## Risks
Enums are ABI/source coordination points across many components. Name spelling helpers and CUDA compatibility rules must stay aligned with diagnostics and lowering.

## Test/Build Signals
Build coverage is broad. Tests should cover operator spellings, IgnoreTKR formatting, CUDA data attribute compatibility, external assembly naming, and language constants used by semantic diagnostics.
