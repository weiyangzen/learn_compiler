# Research: sources/llvm-project/clang/test/OpenMP/nvptx_parallel_num_threads_strict_messages.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_parallel_num_threads_strict_messages.cpp`
Purpose: diagnostic-only test for OpenMP 6.0 `num_threads(strict: ...)` on NVPTX, ensuring the compiler warns that `strict` is unsupported on GPU targets and ignored.

Important symbols/configuration: macro partitions `F1`/`F2`/`F3`, `TARGET`, `-fopenmp-version=60`, and `expected-warning` annotations tied to `parallel` and `target parallel` forms. It also exercises `severity(...)` and `message(...)` clauses alongside `num_threads(strict: ...)`. Integration role: checks semantic diagnostics rather than IR, across member functions, templates, and static functions. Risks/study notes: only warnings under `TARGET` matter; the host compile is expected clean. This file is mainly a matrix for parser/semantic coverage, not execution semantics.
