# Research: sources/llvm-project/clang/test/CodeGen/mips-varargs.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-varargs.c`
Purpose: detailed ABI test for `va_arg` on MIPS O32/N32/N64. Key symbols/config: `test_i32`, `test_i64`, `test_ptr`, `test_v4i32`, pointer-alignment/chunk-size macros in checks, `llvm.va_start/end`, and `llvm.ptrmask` for alignment rounding; integration role is core varargs lowering coverage across ABI families; study note is promotion chunk size and max alignment differ sharply between O32 and the newer ABIs.
