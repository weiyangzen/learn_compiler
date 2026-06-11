# Research: sources/llvm-project/clang/test/OpenMP/vla_crash.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/vla_crash.c`
Purpose: codegen regression for VLAs captured into OpenMP serialized parallel regions, plus warning preservation for incompatible pointer types. Important symbols are globals `a`, functions `foo`/`bar`, VLA-shaped pointers `int (*b)[a]`, `int *(**c)[a]`, and the checked outlined functions `foo.omp_outlined` / `bar.omp_outlined` with VLA extents passed as `i64` parameters. Dependencies/integration: OpenMP outlining, VLA type capture, pointer arithmetic/codegen, and serialized parallel runtime calls. Risk/study note: VLA lowering is brittle because runtime shape arguments and pointee types must stay aligned across host and outlined functions.
