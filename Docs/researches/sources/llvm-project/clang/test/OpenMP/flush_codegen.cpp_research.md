# Research: sources/llvm-project/clang/test/OpenMP/flush_codegen.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/flush_codegen.cpp`
- Purpose: IR-generation test for `omp flush` under OpenMP 5.1/6.0, old/new IR builder paths, PCH replay, and simd-only mode.
- Important symbols/configuration: `tmain<T>()`, `main`, six flush forms, `CHECK` expectations for six `__kmpc_flush` calls in full OpenMP, and `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}`.
- Dependencies: OpenMP runtime lowering to `__kmpc_flush`, both codegen pipelines (`-fopenmp-enable-irbuilder` on/off), and exception/debug-info capable emission.
- Integration role: confirms every flush spelling lowers uniformly to runtime flush calls, while `-fopenmp-simd` suppresses OpenMP runtime emission entirely.
- Risks: does not distinguish semantic differences among memory-order spellings at IR level; it mostly checks call presence. Runtime API or builder refactors can cause broad churn.
- Study notes: the absence checks for simd-only mode are as important as the positive checks.
