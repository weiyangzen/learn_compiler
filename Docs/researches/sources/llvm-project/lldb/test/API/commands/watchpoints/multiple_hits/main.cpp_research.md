# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_hits/main.cpp

## Purpose
This C++ inferior creates a large aligned memory write so LLDB can test multiple watchpoints firing from one instruction.

## Important APIs/Data Structures
The central data structure is `alignas(16) uint8_t buf[32]`. `main` initializes part of the buffer and then uses architecture-specific inline assembly to write a larger block.

## Control Flow
`main` first calls `memset(buf, UINT32_MAX, 8)`. On x86, ARM, AArch64, or MIPS it emits inline assembly that touches `buf`, then returns. The Python test watches two positions in `buf` before this write executes.

## Dependencies
Depends on `stdint.h`, `stdio.h`, `string.h`, compiler support for `alignas`, and target-specific inline assembly syntax.

## Integration Points
Built by `multiple_hits/Makefile` and driven by `TestMultipleHits.py`, which locates `buf` as a global variable through LLDB's SB API.

## Risks
- Assembly is architecture-specific and may need skips or replacement code for unsupported compilers/targets.
- The test requires a single instruction to write at least `2*sizeof(void*)` bytes to maintain its purpose.
- Changing buffer alignment or size can invalidate watchpoint placement assumptions.

## Test and Build Signals
- C++ compilation succeeds for the active target architecture.
- LLDB observes a watchpoint stop after the wide write instruction.
