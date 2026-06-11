# Research: sources/llvm-project/clang/lib/Sema/OpenCLBuiltins.td

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/OpenCLBuiltins.td`

- Purpose: TableGen source for OpenCL builtin declarations used when Clang resolves unresolved OpenCL function names under `-fdeclare-opencl-builtins`.
- Core configuration classes:
  - `Version`, `AddressSpace`, `FunctionExtension`, `TypeExtension`.
  - `QualType`, `Type`, and derived type constructors: `VectorType`, `PointerType`, `ConstType`, `VolatileType`, `ImageType`, `EnumType`, `TypedefType`.
  - `TypeList`, `IntList`, `GenericType` for overload families.
  - `Builtin` plus attribute tuple `Attr` (`Pure`, `Const`, `Convergent`).
- Important modeling details:
  - `ImageType` injects extra type-extension requirements for writable `image3d_t`, read-write images, and depth-image builtins.
  - `concatExtension` composes extension requirements for generated variants.
  - `GenericType` expresses OpenCL “gentype” families and vector-width cartesian products.
- Visible builtin coverage is extensive:
  - Scalar/vector conversions, work-item queries, math/common/geometric/relational builtins.
  - Address-space-sensitive pointer builtins (`MathWithPointer`, `VloadVstore`, `VloadVstoreHalf`).
  - Synchronization, async copy/prefetch, atomics (legacy and OpenCL 2.0 explicit variants), image read/write/query APIs, work-group functions, device enqueue, subgroup APIs, Intel subgroup extensions, ARM dot-product, AMD media ops.
- Dependencies/integration:
  - Comments reference an emitter/backend that turns these records into builtin declarations; `QualType.TypeExpr` strings are evaluated in that generation path.
  - The file depends on Clang address-space enums (`clang::LangAS::*`) and helper hooks like `getOpenCLEnumType(...)` / `getOpenCLTypedefType(...)`.
- ABI/tooling relevance:
  - This file is effectively the declarative ABI surface for OpenCL builtin overloads, type qualifiers, address spaces, version gating, and extension gating.
  - Wrong entries here change overload resolution and generated builtin availability without touching C++ Sema code.
- Risks:
  - Combinatorial generation is large; small template changes can affect many overloads.
  - Address-space or extension-gating mistakes are easy to introduce and hard to spot manually.
  - The file documents emitter limitations explicitly, e.g. some spec “gentype” forms and enum-handling gaps are approximated rather than modeled exactly.
- Study note: start with the type system classes and `Builtin` schema, then inspect multiclasses (`MathWithPointer`, `VloadVstore`, `BuiltinAtomicExplicit`, `OpenCL2Atomics`) because they explain most of the file’s structure.
