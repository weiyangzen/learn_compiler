# Research: sources/llvm-project/clang/test/Driver/fembed-bitcode.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fembed-bitcode.c`
Purpose: ensures `-fembed-bitcode=all` does not disturb other target properties or inject debug-compilation-dir noise across x86_64, armv7, arm64, Hexagon, and wasm; notable checks include target ABI and wasm atomics under `-pthread`. Role: regression guard around bitcode embedding side effects. Risk: incidental flag changes in cc1 output.
