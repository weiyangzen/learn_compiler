# Research: sources/llvm-project/clang/test/CodeGen/swift-async-extended-fp.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/swift-async-extended-fp.c`
Purpose: assembly-level regression for `-fswift-async-fp` modes (`auto`, `never`, `always`) on Darwin x86_64 and arm64. `async_context_1` is empty, but its prologue should either set the extended frame-pointer flag directly, reference `_swift_async_extendedFramePointerFlags`, or do neither depending on target OS version and mode. Risk is version-gated ABI logic regressing silently.
