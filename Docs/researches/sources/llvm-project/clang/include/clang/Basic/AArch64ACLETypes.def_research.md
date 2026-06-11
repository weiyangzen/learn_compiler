# Research: sources/llvm-project/clang/include/clang/Basic/AArch64ACLETypes.def

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AArch64ACLETypes.def`
- Purpose: macro-driven type database for AArch64 Neon/SVE builtin and pseudo-builtin types, used to generate consistent declarations/enums/singletons in multiple compilation units.
- Important symbols/configuration: defines fallback macros for `NEON_VECTOR_TYPE`, `SVE_TYPE`, `SVE_VECTOR_TYPE_*`, `SVE_PREDICATE_TYPE_*`, `SVE_OPAQUE_TYPE`, and `SVE_SCALAR_TYPE`; the body enumerates Neon vectors, SVE scalar/vector/predicate/opaque types, including tuple arities (`NF`) and element metadata.
- Dependencies/integration: consumed by includers that predefine the macros to emit AST builtin types, mangling tables, or target metadata; the file is pure data plus macro plumbing. Risks/study notes: macro signatures must stay synchronized with includers, and the final `#undef` cleanup is part of the contract; tuple/vector metadata is ABI-relevant for builtin type identity.
