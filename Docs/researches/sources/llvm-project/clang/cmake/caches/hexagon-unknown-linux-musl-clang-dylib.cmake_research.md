# Research: sources/llvm-project/clang/cmake/caches/hexagon-unknown-linux-musl-clang-dylib.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/hexagon-unknown-linux-musl-clang-dylib.cmake`
Enables monolithic shared LLVM/Clang dylib linking and clears `LLVM_VERSION_SUFFIX` so produced SONAMEs are acceptable to `lld`. It is a binary-packaging tweak for the Hexagon toolchain flow. ABI/tooling relevance is high because library naming and linkage mode change consumer behavior.
