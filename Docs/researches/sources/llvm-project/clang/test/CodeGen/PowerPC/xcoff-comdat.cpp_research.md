# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/xcoff-comdat.cpp

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/xcoff-comdat.cpp`
Purpose: Ensures AIX/XCOFF codegen does not emit LLVM `comdat` for this C++ vtable-related pattern.

Important symbols/configuration: Class `a` with inline virtual `d()` and out-of-line `e()`; single `CHECK-NOT: = comdat`.

Dependencies: C++ virtual function emission under XCOFF.

Integration role: Guards object-format-specific linkage policy differences versus ELF/COFF.

Risks: Small but important: introducing comdat on XCOFF would be a format/ABI mismatch.

Study notes: The test is intentionally minimal because only absence of comdat matters.
