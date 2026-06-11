# Research: sources/llvm-project/clang/test/CodeGen/convertvector.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/convertvector.c`
- Purpose: validates `__builtin_convertvector` lowering for float trunc/extend, fp-int conversions, sign/zero extension, and template use from C++ mode.
- Important symbols/configuration: typedefs for several vector widths; functions `flt_trunc`, `flt_ext`, `flt_tosi`, `flt_toui`, `fltd_toui`, `int_zext`, `int_sext`, `int_tofp`, `uint_tofp`, and templated `int_toT_fp`.
- Dependencies/integration/risk/study notes: ties Clang builtin semantics directly to elementwise LLVM conversion ops (`fptrunc`, `fpext`, `fptosi`, `fptoui`, `zext`, `sext`, `sitofp`, `uitofp`); good reference for vector conversion ABI-neutral lowering.
