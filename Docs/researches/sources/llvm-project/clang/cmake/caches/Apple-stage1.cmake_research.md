# Research: sources/llvm-project/clang/cmake/caches/Apple-stage1.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Apple-stage1.cmake`
Apple-flavored stage1 bootstrap preset approximating Apple Clang packaging: install prefix selection from `DT_TOOLCHAIN_DIR`, X86-only targeting, many test/example/docs/tool reductions, Darwin-specific compiler-rt disables, and bootstrap passthrough of `CMAKE_OSX_ARCHITECTURES`. It also defines Apple-specific distribution/install targets and points bootstrap to `Apple-stage2.cmake`. Risk/study note: this is intentionally asymmetric with stage2, because stage1 omits arm codegen and embedded runtimes.
