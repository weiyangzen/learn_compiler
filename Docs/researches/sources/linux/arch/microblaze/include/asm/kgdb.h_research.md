# Research: sources/linux/arch/microblaze/include/asm/kgdb.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/kgdb.h`. It acts as a contract consumed by C or assembly code in the same architecture area. 32 32-bit general purpose registers (r0-r31) 6 32-bit special registers (pc, msr, ear, esr, fsr, btr) 12 32-bit PVR 7 32-bit MMU Regs (redr, rpid, rzpr, rtlbx, rtlbsx, rtlblo, rtlbhi) ------ 57 registers

## Important APIs/Data Structures
Primary declared types: pt_regs. Declared entry points/helpers: microblaze_kgdb_break, arch_kgdb_breakpoint. Macro surface: __MICROBLAZE_KGDB_H__, CACHE_FLUSH_IS_SAFE, BUFMAX, NUMREGBYTES, BREAK_INSTR_SIZE.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as microblaze_kgdb_break, arch_kgdb_breakpoint. Compile-time flow is shaped by macros like __MICROBLAZE_KGDB_H__, CACHE_FLUSH_IS_SAFE, BUFMAX, NUMREGBYTES, BREAK_INSTR_SIZE, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably microblaze_kgdb_break, arch_kgdb_breakpoint.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
