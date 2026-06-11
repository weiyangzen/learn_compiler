# Research: sources/llvm-project/clang/test/OpenMP/teams_generic_loop_collapse_codegen.cpp

Source group: `group-006015-29b73d19ff52`
Grouped report: `Docs/researches/groups/group-006015-29b73d19ff52_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_generic_loop_collapse_codegen.cpp`
- Purpose: regression/codegen test for `#pragma omp target` + `#pragma omp teams loop collapse(...)`, covering both fixed-size arrays and VLAs, plus host fallback paths and outlined device entry generation.
- Configuration surface: two gated test bodies, `CK1` and `CK2`. `CK1` exercises `SS<T, X, Y>::foo()` and `teams_template_struct()`. `CK2` exercises a template `tmain<T,n,m>()` and a non-template `main()` with runtime-sized arrays. Each is compiled for `powerpc64le` and `i386`, with PCH round-trips and `-fopenmp-simd` negative checks.
- Important symbols: `SS`, `teams_template_struct`, `tmain`, `main`, generated offload entries such as `__omp_offloading_*`, runtime calls `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4/_8`, and `__kmpc_for_static_fini`.
- Codegen expectations: the checks validate construction of `__tgt_kernel_arguments`, base pointer / pointer / mapper arrays, offload size and maptype tables, and host fallback calls when `__tgt_target_kernel` returns nonzero. For collapsed loops, the IR must flatten nested iteration spaces into a single IV and reconstruct `i`/`j` via divide/remainder arithmetic.
- ABI / target-width angle: `CHECK1/CHECK9` vs `CHECK3/CHECK11` verify 64-bit versus 32-bit pointer layouts, alignment, sign-extension conventions, and VLA handling differences. `CK2` additionally checks that dynamic bounds force `i64` combined-IV scheduling on PPC and mixed `i32`/`i64` size bookkeeping on i386.
- Dependencies: Clang OpenMP lowering, target offload runtime ABI, LLVM intrinsics such as `llvm.stacksave`, `llvm.stackrestore`, and `llvm.memcpy`, plus FileCheck-generated assertions from `utils/update_cc_test_checks.py`.
- Integration role: this file sits at the compiler/runtime boundary and ensures `teams loop collapse` lowering stays stable across template instantiation, member functions, VLAs, PCH, host fallback, and two target ABIs.
- Risks / watchpoints: these checks are brittle around symbol names, line-number-derived region IDs, kernel argument layout, and integer-width choices. Any change in loop-flattening math, mapping policy, or runtime entry signature can invalidate large parts of the file.
- Study notes: compare the fixed-trip `56088`/`56087` bounds in `CK1` with the runtime-computed collapsed bound in `CK2`; the test is mainly about how Clang materializes combined loop spaces and marshals them into offload/runtime calls, not about functional loop results.
