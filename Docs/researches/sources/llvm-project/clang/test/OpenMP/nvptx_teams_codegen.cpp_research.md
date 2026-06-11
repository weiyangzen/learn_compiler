# Research: sources/llvm-project/clang/test/OpenMP/nvptx_teams_codegen.cpp

Source group: `group-005890-65234c3285d6`
Grouped report: `Docs/researches/groups/group-005890-65234c3285d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_teams_codegen.cpp`

- Purpose: broad NVPTX OpenMP `teams` codegen regression test covering plain `target` + `teams` regions, template instantiations, and explicit `num_teams`/`thread_limit` clauses.
- Source shape: two conditional test programs. `CK1` checks simple `target` then `teams` regions in both `main` and template `tmain(T argc)`. `CK2` adds local variables `a` and `b` and uses `num_teams(a) thread_limit(b)` in both functions.
- Important configuration: eight `RUN:` lines split into `CK1` and `CK2`, each validated for 64-bit and 32-bit host/device combinations. `CHECK1`/`CHECK2` cover the simple case; `CHECK3`/`CHECK4` cover clause-bearing teams regions.
- Important symbols: expected offloading entries such as `__omp_offloading_*_main_l23`, `*_main_l64`, and template entries `__omp_offloading_*__Z5tmainIPPcEiT__l15` / `_l53`; runtime calls include `__kmpc_target_init`, `__kmpc_alloc_shared`, `__kmpc_free_shared`, `__kmpc_global_thread_num`, and `__kmpc_target_deinit`.
- Dependencies: relies on Clang’s host/device outlining contract and OpenMP NVPTX runtime support for shared argument marshalling. The checks also depend on C++ template mangling and ABI-width-specific pointer sizes.
- Integration role: validates a key NVPTX lowering rule called out in the source comments: on the device side, the `teams` region is not separately outlined into a forked teams runtime construct; instead the target entry allocates shared storage for captured variables and directly invokes an outlined body.
- Risks: fragile to line movement because the checked symbol names encode source line numbers; also brittle to changes in shared-memory argument passing, pointer-size-sensitive `__kmpc_alloc_shared` sizes, and optimizer decisions around trivial stores like `argc = 0` or `argc = null`.
- Study notes: this file is useful for understanding the NVPTX-specific distinction between source `target`/`teams` syntax and actual device IR structure. Compare `CK1` with `CK2` to see that `num_teams` and `thread_limit` appear in captured entry signatures but do not materially change the outlined body in these minimal examples.
