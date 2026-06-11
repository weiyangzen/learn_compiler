# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_lastprivate_codegen.cpp

Source group: `group-005855-cb50b0b12780`
Grouped report: `Docs/researches/groups/group-005855-cb50b0b12780_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_lastprivate_codegen.cpp`
- Purpose: IR codegen regression for `#pragma omp distribute parallel for lastprivate(...)` under OpenMP target offload, covering both a lambda-based case (`LAMBDA`) and a non-lambda/template case, with FileCheck assertions on generated LLVM IR.
- Important symbols/configuration: `S<T>` is the test payload type with user-defined ctor/dtor/conversion; `tmain<T>()` and `main()` create scalar, array, reference, static, and volatile lastprivate cases; duplicated clause entries like `s_arr, s_arr, var, var` exercise repeated handling. `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, PCH/non-PCH, and `powerpc64le` vs `i386`.
- Dependencies: relies on Clang test harness substitutions (`%clang_cc1`, `%t`), `FileCheck`, and OpenMP runtime/offload ABI symbols visible in checks such as `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, and `__tgt_target_kernel`.
- Integration role: validates lowering of combined `target` + `teams` + `distribute parallel for` into nested outlined functions and offload entry points, including host fallback paths, mapping arrays (`.offload_sizes`, `.offload_maptypes`), PCH stability, and the fact that `-fopenmp-simd` must not emit OpenMP runtime/offload calls.
- Risks: highly brittle by design. The test is sensitive to pointer size/alignment differences (`i64`/8-byte on PPC64LE vs `i32`/4-byte on i386), exact runtime call structure, constructor/destructor sequencing for `S<T>` arrays, and current lowering strategy for `lastprivate` copies of scalars, arrays, references, and class objects.
- Study notes: `CHECK1`/`CHECK3` cover the lambda path and show volatile/reference lastprivate propagation; `CHECK9`/`CHECK11` cover the non-lambda/template path and show object construction, array copy-back, destructor cleanup, and explicit offload kernel argument packing. A good reading order is host `main` -> offload entry -> team outlined fn -> parallel outlined fn.
