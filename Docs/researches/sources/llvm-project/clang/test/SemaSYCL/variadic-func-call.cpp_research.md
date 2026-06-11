# Research: sources/llvm-project/clang/test/SemaSYCL/variadic-func-call.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/variadic-func-call.cpp`
Device-mode SYCL test ensuring variadic functions are rejected inside kernel-callable code. The harness uses `sycl_entry_point` plus plain variadic functions, namespace-qualified variants, a variadic constructor/call operator in `S`, an overloaded non-variadic/variadic pair, and a nested call through `foo()` to verify note chains. It integrates with device Sema restrictions rather than generic C++ overload rules; the key study point is that only the selected variadic overload is banned, not the existence of an overload set containing one.
