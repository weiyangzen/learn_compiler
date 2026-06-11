# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_nowait_messages.cpp

Source group: `group-005938-5652cec438d4`
Grouped report: `Docs/researches/groups/group-005938-5652cec438d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_nowait_messages.cpp`
- Purpose: version-sensitive diagnostics test for `nowait` syntax on `target parallel`, especially the OpenMP 6.0 change from ignored extra tokens to clause parsing.
- Important symbols/configuration: `RUN:` lines cover OpenMP 5.1, 5.2, and 6.0 under both `-fopenmp` and `-fopenmp-simd`, using verify prefixes `omp-52-and-earlier` and `omp-60-and-later`.
- The examples intentionally use malformed forms like `nowait(`, `nowait (3.14)`, `nowait (argc >> z)`, assignment expressions, and undeclared identifiers, contrasting them with accepted plain `nowait` plus `device(-10u)`.
- Dependencies/integration: this is purely parser/sema behavior, driven by version selection on Apple x86_64 triple.
- Integration role: documents and enforces the shift in treatment of `nowait` tokens on `target parallel` between older language versions and OpenMP 6.0.
- Risks: because the older behavior intentionally accepts and ignores garbage as “extra tokens,” parser recovery changes can alter whether a case is warned about or hard-errors. This file is therefore a spec-compatibility lock.
- Study notes: the main value is comparative: the same source line is expected to warn in 5.x but error in 6.0, so the file doubles as an executable changelog for `nowait` parsing.
