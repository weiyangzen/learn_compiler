# Research: sources/linux/arch/sparc/include/asm/kgdb.h

## Purpose
Defines the SPARC KGDB register numbering, packet buffer sizing, and breakpoint interface used by the architecture’s remote debugger support.

## Important APIs/Data Structures
- `BUFMAX` differs for SPARC32 and SPARC64.
- `enum regnames` maps GDB register slots for globals, outs, locals, ins, floating-point state, and architecture-specific control registers.
- `NUMREGBYTES`, `kgdb_trap`, `arch_kgdb_breakpoint`, `BREAK_INSTR_SIZE`, and `CACHE_FLUSH_IS_SAFE`.

## Control Flow
Trap handlers call `kgdb_trap()` with register state, and KGDB packet logic uses the enum ordering and byte count to serialize or restore registers in GDB’s expected format.

## Dependencies
- Sensitive to `CONFIG_SPARC32`.
- Consumed by architecture kgdb implementation code.

## Integration Points
SPARC exception handling, remote serial debugging, and breakpoint installation rely on this register contract.

## Risks
GDB register ordering is an ABI; any mismatch breaks debugging in opaque ways. The SPARC32/SPARC64 split means edits must preserve both layouts.

## Test/Build Signals
Build signal is successful kgdb compilation. Runtime signals are working remote register reads/writes and reliable architecture breakpoints.
