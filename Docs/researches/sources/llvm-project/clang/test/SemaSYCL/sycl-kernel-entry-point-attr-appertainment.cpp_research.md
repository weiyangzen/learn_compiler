# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-appertainment.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-appertainment.cpp`
Purpose: exhaustive appertainment and semantic rule coverage for `clang::sycl_kernel_entry_point`. Important symbols: valid `ok1`..`ok17`, invalid `bad1`..`bad45`, kernel-name templates `KN/BADKN`. Dependencies: host/device SYCL across C++17/20/23 with exceptions enabled. Integration role: defines the frontend contract: only `void` functions, no constructors/destructors/coroutines/variadics/deleted/defaulted/constexpr/consteval/noreturn/function-try-blocks/explicit-object-parameter forms, plus redeclaration rules. Risks: extremely policy-dense and standards-evolving; many cases are sensitive to new C++ features. Study notes: this is the central spec-by-tests file for the newer SYCL kernel entry-point attribute.
