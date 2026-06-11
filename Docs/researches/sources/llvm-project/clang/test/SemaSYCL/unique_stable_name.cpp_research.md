# Research: sources/llvm-project/clang/test/SemaSYCL/unique_stable_name.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/unique_stable_name.cpp`
Large semantic test for `__builtin_sycl_unique_stable_name`, especially around lambdas whose mangling can change when later used in kernel naming contexts. `kernel_single_task`, `kernel1func`/`kernel2func`, the many `l*` lambdas, macro `MACRO`, and template helpers like `S<Tangerine,...>` probe when prior stable-name queries must or must not be invalidated; the tail also checks bad type names, unevaluated operands, VLA interaction, and template instantiation notes. Integration-wise this covers the SYCL stable-name builtin’s dependence on kernel mangling and lexical ordering; the main risk is either missed invalidation or over-eager rejection.
