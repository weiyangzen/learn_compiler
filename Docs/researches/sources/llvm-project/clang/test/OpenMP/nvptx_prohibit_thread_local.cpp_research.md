# Research: sources/llvm-project/clang/test/OpenMP/nvptx_prohibit_thread_local.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_prohibit_thread_local.cpp`
Purpose: semantic test that thread-local storage is rejected on NVPTX device code paths reached from an OpenMP target region.

Important symbols/configuration: namespace-scope `thread_local` variables, `thread_local` static members in `S`, local `thread_local` declarations in `foo`/`bar`, and the call chain `main -> usage -> foo`. `expected-error` and `expected-note` annotations verify both direct declaration errors and use-site errors when TLS entities are referenced on the device. Integration role: guards a target restriction in Clang’s semantic analysis for OpenMP offloading. Risks/study notes: names like `allow_ns_scope`/`allow_local` are misleading here; they are not exercised in a way that proves allowance. The real coverage comes from device-reachable uses under `#pragma omp target`.
