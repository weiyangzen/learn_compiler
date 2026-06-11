# Research: sources/llvm-project/clang/test/Driver/wasm-toolchain-lto.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/wasm-toolchain-lto.c`
Focused linker-path test for wasm LTO with a known OS (`wasm32-wasi`): optimized `-flto` links should search `/foo/lib/wasm32-wasi/llvm-lto/`. Small but ABI/toolchain relevant because runtime library search roots change under LTO.
