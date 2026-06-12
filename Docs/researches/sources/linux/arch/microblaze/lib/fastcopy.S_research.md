# Research: sources/linux/arch/microblaze/lib/fastcopy.S

## Purpose
Provides optimized assembly implementations of `memcpy` and `memmove` for MicroBlaze when `CONFIG_OPT_LIB_ASM` is enabled.

## Important APIs/Data Structures
Defines global `memcpy` and `memmove` entry points with separate ascending and descending copy paths and many alignment-specialized labels for block, word, and tail copying.

## Control Flow
`memcpy` uses the ascending path, aligns source/destination, copies large blocks using unrolled loops and alignment-specific variants, then finishes with word and byte tails. `memmove` selects the descending implementation when overlap requires backward copying; otherwise it reuses the ascending logic. Multiple `u1/u2/u3` variants handle misalignment combinations explicitly.

## Dependencies
Depends on MicroBlaze register semantics and the architecture ABI for returning destination pointers.

## Integration Points
Selected by `lib/Makefile` instead of the C `memcpy.c`/`memmove.c` implementations. Exported symbol names are also re-exported in `microblaze_ksyms.c`.

## Risks
This is performance-sensitive hand-written assembly with many alignment subcases; overlap or alignment bugs would corrupt arbitrary kernel memory.

## Test/Build Signals
Build signal is selection via `CONFIG_OPT_LIB_ASM`. Runtime signal is stable high-throughput copy behavior under varied alignment and overlap patterns.
