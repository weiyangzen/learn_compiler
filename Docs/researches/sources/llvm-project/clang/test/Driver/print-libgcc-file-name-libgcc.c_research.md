# Research: sources/llvm-project/clang/test/Driver/print-libgcc-file-name-libgcc.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-libgcc-file-name-libgcc.c`
Purpose: complementary check that `-rtlib=libgcc` makes `-print-libgcc-file-name` resolve `libgcc.a`. Important dependency is `REQUIRES: libgcc`, which gates the test on toolchain availability. Integration role: guards the runtime-library selection branch opposite to compiler-rt. Risk/study note: intentionally tiny; it verifies policy, not path structure.
