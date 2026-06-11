# Research: sources/llvm-project/clang/test/OpenMP/parallel_num_threads_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_num_threads_codegen.cpp`
- Purpose: IR test for `num_threads(...)` lowering on `parallel`, including OpenMP 6.0 `strict:` modifier and associated `severity/message` metadata path.
- Important symbols/configuration: template `tmain<T,C>()`, class `S` with throwing `operator char()`, and `OMP60` conditional blocks cover constant integers, converted expressions, template constants, temporary object evaluation, and strict-mode runtime calls. `STR`/`DEF_LOC_2` checks pin the source-location object used by runtime APIs.
- Dependencies: expects `__kmpc_global_thread_num`, `__kmpc_push_num_threads`, `__kmpc_push_num_threads_strict`, and `__kmpc_fork_call`. Exception-enabled runs verify that evaluating the thread-count expression respects C++ object lifetime and invoke semantics.
- Integration role: proves that Clang computes thread-count expressions before forking, lowers strict mode to the newer runtime entrypoint, and passes severity/message information as integers plus string pointer.
- Risks: tight coupling to runtime ABI naming and the numeric encoding of severity (`fatal` vs `warning`). The strict-mode checks are version-gated and can break if the runtime API or lowering contract changes.
- Study notes: follow the distinction between ordinary `push_num_threads` and `push_num_threads_strict`; the latter adds policy/severity/message operands, while the former only pushes the final integer count.
