# Research: sources/linux/arch/parisc/include/asm/kgdb.h

## Purpose
Defines PARISC KGDB register mapping, breakpoint encoding, and debugger interaction constants.

## Important APIs/Data Structures
Named structures: `struct parisc_gdb_regs`. Defined inline/local routines: `arch_kgdb_breakpoint`. Important macros/constants: `BREAK_INSTR_SIZE`, `PARISC_KGDB_COMPILED_BREAK_INSN`, `PARISC_KGDB_BREAK_INSN`, `NUMREGBYTES`, `BUFMAX`, `KGDB_MAX_BREAKPOINTS`, `CACHE_FLUSH_IS_SAFE`.

## Control Flow
The header is data-heavy; trap handling and kgdb core code read these constants to capture and restore machine state.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Consumed by exception handling, breakpoint trap code, and the generic KGDB core.

## Risks
Register-number mismatches or bad breakpoint encoding can make live debugging unsafe or unusable.

## Test/Build Signals
Signals are successful kgdb builds and reliable breakpoint/continue/single-step behavior on PARISC targets.
