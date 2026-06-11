# Research: sources/llvm-project/clang/cmake/caches/hexagon-unknown-linux-musl-clang.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/hexagon-unknown-linux-musl-clang.cmake`
Base Hexagon Linux-musl toolchain preset: Hexagon-only backend, default target triple, libc++/compiler-rt/libunwind/lld defaults, projects `clang;lld`, no tests/docs, and explicitly leaves `LLVM_INSTALL_TOOLCHAIN_ONLY` off due to later-build issues. Integration role is the foundation that the other Hexagon caches extend. Study note: the comment calls out an unresolved packaging problem around toolchain-only installs.
