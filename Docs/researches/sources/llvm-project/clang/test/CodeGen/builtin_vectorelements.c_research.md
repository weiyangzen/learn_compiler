# Research: sources/llvm-project/clang/test/CodeGen/builtin_vectorelements.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_vectorelements.c`
Test for `__builtin_vectorelements` across fixed-size vectors, ext vectors, ARM NEON, ARM SVE, and RISC-V V. Fixed-width cases constant-fold to literal counts, while scalable vectors lower to `llvm.vscale * factor`; study note: this builtin reports logical element count, which is why x86 SIMD types are explicitly excluded.
