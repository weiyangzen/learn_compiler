# Research: sources/linux/tools/arch/arm64/include/asm/brk-imm.h

## Purpose
This header defines arm64 `BRK` immediate values used by kernel and tools to classify software breakpoints and fault traps.

## Important APIs/Data Structures
Constants include immediates for kprobes, uprobes, kretprobes, generic faults, KGDB, BUG, KASAN, UBSAN, and CFI. It also defines masks and fields such as `KASAN_BRK_MASK`, `UBSAN_BRK_MASK`, `CFI_BRK_IMM_TARGET`, `CFI_BRK_IMM_TYPE`, `CFI_BRK_IMM_BASE`, and `CFI_BRK_IMM_MASK`.

## Control Flow
There is no runtime flow in the header. Tools use these constants to encode or decode arm64 breakpoint instructions and trap reasons.

## Dependencies
It uses `GENMASK` for CFI bit fields, so includers must provide the standard bit macro environment used by tools headers.

## Integration Points
Perf, objtool-like analyzers, debuggers, or test tools can include this to interpret arm64 trap immediates consistently with the kernel.

## Risks
Immediate values are part of debugging and fault-classification contracts. Wrong values would misclassify traps or collide with other breakpoint users.

## Test/Build Signals
Compile-time inclusion with `GENMASK` available and correct decoding of arm64 BRK instructions in tooling are the expected validation signals.
