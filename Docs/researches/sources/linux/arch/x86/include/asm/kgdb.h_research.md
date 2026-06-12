# Research: sources/linux/arch/x86/include/asm/kgdb.h

## Purpose
Defines x86 KGDB register numbering, breakpoint properties, and ABI constants used by the GDB remote stub.

## Important APIs/Data Structures
- Key data structures: structs `pt_regs`; enums `regnames`.
- Important macros/constants: `_ASM_X86_KGDB_H`, `BUFMAX`, `GDB_ORIG_AX`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `GDB_ORIG_AX`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, `GDB_ADJUSTS_BREAK_OFFSET`

## Control Flow
Mostly declarative: KGDB code consults the register enums, buffer sizes, and breakpoint constants when marshaling packets and planting traps.

## Dependencies
- Direct includes: `<asm/ptrace.h>`.
- Build signal from the file itself: approximately 92 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by x86 KGDB support to translate pt_regs into the remote protocol’s register order and to manage software breakpoints.

## Risks
Debugger ABI mismatches are easy to miss until interactive debugging fails or reports the wrong registers.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
