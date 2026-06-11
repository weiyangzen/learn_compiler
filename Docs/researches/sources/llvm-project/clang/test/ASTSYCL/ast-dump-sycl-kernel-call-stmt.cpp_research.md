# Research: sources/llvm-project/clang/test/ASTSYCL/ast-dump-sycl-kernel-call-stmt.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTSYCL/ast-dump-sycl-kernel-call-stmt.cpp`
Comprehensive AST-dump regression for synthesized `SYCLKernelCallStmt` / `UnresolvedSYCLKernelCallStmt` bodies created by `[[clang::sycl_kernel_entry_point(... )]]`. It checks host/device modes, PCH serialization, templated and explicit specializations/instantiations, argument forwarding, outlined function generation, mangled kernel-name string literals, member `sycl_kernel_launch`, and incomplete parameter-type handling; this is a core frontend contract for SYCL kernel-entry lowering.
