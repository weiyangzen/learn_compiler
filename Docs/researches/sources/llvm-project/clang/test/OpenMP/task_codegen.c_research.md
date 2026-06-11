# Research: sources/llvm-project/clang/test/OpenMP/task_codegen.c

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_codegen.c`
- **Purpose:** C codegen regression test for OpenMP task lowering with `depend`, `depobj`, `detach`, nested `taskgroup`, and iterator-expanded dependencies.
- **Important symbols/config:** `main` builds a combined dependency VLA from direct deps and depobj payloads, obtains a completion event via `__kmpc_task_allow_completion_event`, and emits `__kmpc_omp_task_with_deps`; `bar` checks iterator-based `depend(iterator(unsigned k=0:i:2), in: a[k][i])` expansion inside an `omp for`.
- **Dependencies/integration:** FileCheck matches runtime calls, stack VLA allocation, dependence record packing, and loop-generated dependency enumeration; SIMD-only mode again asserts absence of runtime/task target calls.
- **Risks/study notes:** highly coupled to exact ABI-facing IR shapes (`kmp_depend_info`, runtime call signatures, byte-size math), so it is a key guard for binary-tooling compatibility but can be brittle under refactors.
