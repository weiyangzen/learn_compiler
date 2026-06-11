# Research: sources/llvm-project/clang/test/CodeGen/math-libcalls-tbaa-indirect-args.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/math-libcalls-tbaa-indirect-args.c`
Purpose: regression test for TBAA metadata on FP libcalls when arguments or results are passed indirectly. It covers `powl`, `cargl`, and `ilogbl` across many ABIs, especially awkward ones like MinGW32 long double by-reference passing, and ensures integer-returning math libcalls can carry `int` TBAA while the loads/stores used to marshal indirect FP arguments use `long double` TBAA instead of incorrectly tagging the call setup as integer accesses. Integration role: this prevents alias-analysis miscompilations caused by over-aggressive metadata on ABI-mandated temporary buffers. Risk/study note: the file is fundamentally about ABI-sensitive IR details, so it is best read together with each platform’s calling convention.
