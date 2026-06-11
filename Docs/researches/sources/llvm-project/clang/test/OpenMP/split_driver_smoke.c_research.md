# Research: sources/llvm-project/clang/test/OpenMP/split_driver_smoke.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_driver_smoke.c`
Driver-level smoke test, not front-end Sema/codegen, ensuring `clang -###` forwards `-fopenmp-version=60` when compiling a source that uses `split`. The source body is incidental; the important check is the invocation text containing `-fopenmp-version=60`. Dependencies are Clang driver option plumbing and x86 target registration. Risk is that split support exists in cc1 but the driver drops the version flag.
