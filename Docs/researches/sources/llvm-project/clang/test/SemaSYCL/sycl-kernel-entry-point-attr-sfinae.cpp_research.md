# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-sfinae.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-sfinae.cpp`
SYCL semantic regression test for `[[clang::sycl_kernel_entry_point(...)]]` on function templates during overload resolution and specialization. Key symbols are `ok1`, `ok2`, `ok3`, the dummy `sycl_kernel_launch`, and incomplete/selector types `S1/S2/S3` and `Select3`; the `RUN` lines cover host/device and C++17/20. Integration role is guarding Clang Sema against premature attribute instantiation or propagation into explicit specializations; the visible `FIXME`s mark current nonconforming behavior and the main risk is spurious hard errors from what should be SFINAE-like failures.
