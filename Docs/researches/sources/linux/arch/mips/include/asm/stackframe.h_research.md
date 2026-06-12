# Research: sources/linux/arch/mips/include/asm/stackframe.h

## Purpose
Defines the MIPS exception-entry and exception-return stack frame macros used by low-level assembly paths. It centralizes how registers, CP0 state, stack pointers, and CFI metadata are saved and restored across interrupts, syscalls, and faults.

## Important APIs/Data Structures
Prominent macros/constants: `STATMASK`.

## Control Flow
Runtime flow is encoded as assembler macros such as `SAVE_SOME`, `SAVE_ALL`, `RESTORE_SOME`, and `RESTORE_SP_AND_RET`. The macros branch on user-vs-kernel entry, SMP-vs-UP stack lookup, EVA workarounds, R3000 vs newer return sequences, and optional CPU-specific save/restore paths such as SmartMIPS or Octeon multiplier state.

## Dependencies
Direct dependencies: `linux/threads.h`, `asm/asm.h`, `asm/asmmacro.h`, `asm/mipsregs.h`, `asm/asm-offsets.h`, `asm/thread_info.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Consumed by MIPS entry/exception assembly, unwind consumers that depend on CFI correctness, `thread_info` stack layout constants, and any code expecting `PT_*` register offsets to match the saved frame layout exactly.

## Risks
Very high regression risk because every change affects exception safety, unwinding, and interrupt return semantics. The compile-time `CONFIG_*` matrix is wide, and mismatches with `asm-offsets.h` or `thread_info.h` can silently corrupt context state.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_R3000`, `CONFIG_CPU_HAS_SMARTMIPS`, `CONFIG_CPU_MIPSR6`, `CONFIG_32BIT`, `CONFIG_CPU_CAVIUM_OCTEON`, `CONFIG_SMP`. The header is comparatively large at about 495 lines, which usually means broad config and ABI coverage rather than a single narrow helper. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
