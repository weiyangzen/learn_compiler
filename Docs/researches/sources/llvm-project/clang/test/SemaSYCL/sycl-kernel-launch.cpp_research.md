# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch.cpp`
This is the main SYCL lookup/overload-resolution matrix for the compiler-generated `sycl_kernel_launch<KN>(...)` call emitted from `[[clang::sycl_kernel_entry_point]]` functions. The `ok*` namespaces cover namespace-scope templates, member templates, variable templates with `operator()`, explicit object parameters, ADL, and forwarding/move-only argument forms; the `bad*` namespaces cover undeclared lookup, non-template matches, arity/type mismatches, ambiguity, dependent-base lookup failure, and move/copy failures. Integration-wise it is a broad Sema contract test for runtime-header compatibility; study it as the canonical map of what launch forms Clang accepts and what diagnostics it emits when lookup or overload resolution fails.
