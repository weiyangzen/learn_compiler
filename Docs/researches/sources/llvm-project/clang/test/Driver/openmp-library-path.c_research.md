# Research: sources/llvm-project/clang/test/Driver/openmp-library-path.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/openmp-library-path.c`
- Purpose: verifies OpenMP runtime library search path injection.
- Important configuration: `-fopenmp=libomp` with a fake install dir should add an `-L` pointing into `%S/Inputs/basic_linux_tree`.
- Dependencies/integration: depends on `-ccc-install-dir`-relative runtime discovery.
- Risks/study notes: tiny path-discovery regression test.
