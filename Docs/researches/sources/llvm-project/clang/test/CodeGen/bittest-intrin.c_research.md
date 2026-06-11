# Research: sources/llvm-project/clang/test/CodeGen/bittest-intrin.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bittest-intrin.c`
Purpose: verifies lowering of MSVC bit-test intrinsics across x86_64, ARM, and ARM64 Windows triples. Important APIs are `_bittest*`, `_interlockedbittestand*`, and ARM acquire/release/nf variants; x64 expects inline asm `bt*`/`lock bt*`, while ARM/ARM64 expect byte-address math plus plain loads/stores or `atomicrmw and/or` with the right memory ordering. Integration role: bridges Clang builtin parsing with target-specific IR/asm emission for ABI-compatible Windows intrinsics. Risk/study note: the ARM lowering operates on bytes, so index splitting into high-byte address plus low-bit offset is the core pattern to remember.
