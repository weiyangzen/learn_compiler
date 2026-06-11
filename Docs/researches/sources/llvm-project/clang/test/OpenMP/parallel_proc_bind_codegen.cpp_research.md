# Research: sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_codegen.cpp`
- Purpose: IR test for `proc_bind(master|spread|close)` lowering on `parallel`.
- Important symbols/configuration: `main()` uses `spread` and `close`; template `tmain<T>()` uses `master`. FileCheck asserts calls to `__kmpc_push_proc_bind` with encoded mode values before `__kmpc_fork_call`.
- Dependencies: depends on the OpenMP runtime proc-bind API and Clang’s enum-to-integer mapping. `-fopenmp-simd` path asserts no runtime emission.
- Integration role: verifies that `proc_bind` is lowered as a pre-fork runtime configuration push and that different enum spellings map to distinct runtime constants.
- Risks: sensitive to runtime enum numbering; the test bakes in `spread=4`, `close=3`, `master=2`. Any ABI re-numbering or API change would require synchronized updates.
- Study notes: short file, but important for confirming that proc-bind is not represented only semantically; it has concrete runtime setup.
