# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_msvc.asm

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_msvc.asm`
- Purpose: MASM/MSVC-assembler equivalent of the same SSE4.1 BLAKE3 routines for Windows.
- Important symbols/config: publicly exports already-prefixed LLVM names such as `llvm_blake3_hash_many_sse41` and `_llvm_blake3_hash_many_sse41`; `_TEXT` and `_RDATA` segments hold code and constants. Label names are more descriptive (`outerloop4`, `final3blocks`, `roundloop1/2`).
- Dependencies: same algorithmic constants and SSE4.1 feature set as the GNU file; same Windows x64 calling convention and callee-saved XMM preservation.
- Integration role: selected for MSVC/MASM builds where GAS syntax is unavailable; functionally mirrors the GNU assembly so LLVM gets the same optimized backend across Windows toolchains.
- Risks: source duplication with the GNU file means bug fixes must be kept in sync manually. `_RDATA` declares `CMP_MSB_MASK` as `dd 8 dup(80000000H)`, larger than the 16-byte mask actually consumed, so layout changes here need care.
- Study notes: compare against the GNU file to understand intent; this file is easier to navigate because of named labels, but the core round schedule and transpose logic are the same.
