# Research: sources/linux/arch/arm64/include/asm/brk-imm.h

## Purpose
Assigns immediate values for arm64 `BRK` instructions so subsystems like kprobes, kgdb, BUG/WARN, KASAN, UBSAN, and CFI can reserve non-overlapping trap encodings.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_BRK_IMM_H`, `KPROBES_BRK_IMM`, `UPROBES_BRK_IMM`, `KPROBES_BRK_SS_IMM`, `KRETPROBES_BRK_IMM`, `FAULT_BRK_IMM`, `KGDB_DYN_DBG_BRK_IMM`, `KGDB_COMPILED_DBG_BRK_IMM`, `BUG_BRK_IMM`, `KASAN_BRK_IMM`, ....

## Control Flow
No runtime control flow lives here; the important behavior is namespace partitioning of the 16-bit `BRK` immediate space.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Referenced by debug monitor code, instruction encoding helpers, sanitizers, and trap handlers that decode ESR comment fields.

## Risks
Overlapping ranges would cause one trap consumer to misidentify another subsystem's breakpoint, leading to incorrect exception handling.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
