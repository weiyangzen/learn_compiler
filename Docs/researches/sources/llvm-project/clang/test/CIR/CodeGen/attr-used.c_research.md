# Research: sources/llvm-project/clang/test/CIR/CodeGen/attr-used.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-used.c`
Purpose: minimal regression for `__attribute__((used))` lowering.

- Configuration: CIR and LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `g0`, `f0`, `a0`, and `pr27535`.
- Dependencies/integration: checks only construction of `@llvm.compiler.used`.
- Key behaviors: both functions and globals marked `used` appear in metadata; the `pr27535` case ensures a referenced symbol with `used` still gets preserved properly.
- Risks: order of entries is fixed in the check.
- Study notes: this is the simpler companion to `attr-retain.c`; here only `llvm.compiler.used` matters.
