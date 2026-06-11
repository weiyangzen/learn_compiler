# Research: sources/llvm-project/clang/test/CodeGenSYCL/sycl-kernel-entry-point-exceptions.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/sycl-kernel-entry-point-exceptions.cpp`
- Purpose: Host-side exception-codegen matrix for `sycl_kernel_entry_point` wrappers calling potentially throwing or `noexcept` `sycl_kernel_launch`.
- Important symbols/config: namespaces `ns1`..`ns4`, combinations of throwing/non-throwing wrapper and launcher; checks plain `call` versus `invoke`, personality function, and terminate path.
- Dependencies/integration/risk: This is pure host rewrite behavior, not device entry generation. Risk is incorrect EH scaffolding around implicitly generated launch calls.
