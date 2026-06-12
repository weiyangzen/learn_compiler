# Research: sources/linux/arch/mips/include/asm/unaligned-emul.h

## Purpose
Defines the inline assembly primitives used to emulate unaligned memory loads and stores on MIPS. It covers endian differences, availability of LWL/LWR/LDL/LDR style instructions, and structured fault recovery through exception tables.

## Important APIs/Data Structures
Prominent macros/constants: `_LoadHW`, `_LoadW`, `_LoadHWU`, `_LoadWU`, `_LoadDW`, `_StoreHW`, `_StoreW`, `_StoreDW`, `LoadHWU`, `LoadHWUE`, `LoadWU`, `LoadWUE`.

## Control Flow
The file is almost entirely runtime control encoded in macros. Big-endian and little-endian sections expand to different instruction orderings; CPUs lacking load/store-left/right instructions fall back to bytewise reconstruction; every path emits fixup-table entries so partial unaligned accesses fail with `-EFAULT` instead of taking an unrecoverable exception.

## Dependencies
Direct dependencies: `asm/asm.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by the MIPS unaligned-access emulation machinery and any code that needs the low-level primitive macros rather than open-coding the sequences.

## Risks
Very high because correctness depends on endianness, ISA subset, and fault recovery all lining up. Subtle bugs corrupt reconstructed values or stores only on misaligned inputs.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_NO_LOAD_STORE_LR`. The header is comparatively large at about 779 lines, which usually means broad config and ABI coverage rather than a single narrow helper. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
