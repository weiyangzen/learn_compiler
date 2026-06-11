# Research: sources/llvm-project/clang/test/SemaSYCL/zero-length-arrays.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/zero-length-arrays.cpp`
This file checks that zero-length arrays and pointers/references to such types are diagnosed when captured, returned, or nested into SYCL device code. Important scaffolding includes `kernel`, `ZEROARR`, `Wrapper`, `WrapperOfWrapper`, `Templated`, `KernelSt`, and `offendingFoo`, with both direct local uses and capture-by-copy into lambdas. Integration role is enforcing device ABI/type restrictions across transitive fields and template instantiations; the main risk is missing deep/nested illegal-type discovery or losing note breadcrumbs through kernel/lambda frames.
