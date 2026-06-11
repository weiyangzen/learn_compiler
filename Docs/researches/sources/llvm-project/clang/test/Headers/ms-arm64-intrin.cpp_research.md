# Research: sources/llvm-project/clang/test/Headers/ms-arm64-intrin.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/ms-arm64-intrin.cpp`
- Purpose: MSVC-compatible ARM64 intrinsic lowering test.
- Notes: `__nop` and `_byteswap_{ushort,ulong,uint64}` are checked against `nop` asm and `llvm.bswap.*`; this is a small but ABI-important verification of `<intrin.h>` in Windows ARM64 mode.
