# Research: sources/llvm-project/clang/test/Driver/wasm-toolchain.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/wasm-toolchain.cpp`
C++ counterpart of the wasm toolchain suite: verifies `libc++` vs `libstdc++` link lines, include search roots per sysroot layout, and `eh` / `noeh` library+header segregation under `-fwasm-exceptions`. High-value test for ABI-sensitive C++ runtime layout on wasm.
