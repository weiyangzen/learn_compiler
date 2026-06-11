# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-error.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-error.c`
- Purpose: negative semantic test for z15 vector doubleword shift builtins that require constant immediates.
- Important symbols: `test_integer` calls `vec_sldb` and `vec_srdb` across many vector element types with non-constant `idx`.
- Configuration: `-fsyntax-only -verify` on z15 with zvector enabled.
- Dependencies: `<vecintrin.h>` overload set and builtin diagnostics from `__builtin_s390_vsld` / `__builtin_s390_vsrd`.
- Integration role: ensures Clang rejects dynamic immediates and emits both overload-resolution and constant-range diagnostics, including notes from header wrappers.
- Risks: expected-note line counts in `vecintrin.h` are brittle if header layout changes.
- Study notes: the repeated matrix shows these builtins are type-generic but immediate-restricted uniformly across vector kinds.
