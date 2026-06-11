# Research: sources/llvm-project/clang/test/CIR/CodeGen/base-to-derived.cpp

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/base-to-derived.cpp`
Purpose: validates downcast address adjustment from base subobjects back to derived objects.

- Configuration: `aarch64-none-linux-android21`; CIR, CIR-to-LLVM, and OGCG compared.
- Important symbols: classes `A`, `B`, `X`; functions `castAtoX`, `castBtoX`, `castBReftoXRef`.
- Dependencies/integration: exercises `cir.derived_class_addr` and LLVM pointer arithmetic/select/branch lowering for nullable pointer casts versus non-null reference casts.
- Key behaviors: zero-offset cast from `A*` to `X*` is a no-op and needs no null check; nonzero-offset cast from `B*` to `X*` subtracts 4 bytes and must preserve null; reference cast can omit null handling because references are non-null.
- Risks: layout offset `4` is target/ABI/layout dependent; CIR assumes precise class layout knowledge from the frontend.
- Study notes: useful for understanding CIR’s distinction between nullable pointer and nonnull reference adjustments.
