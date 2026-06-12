# Research: sources/linux/arch/microblaze/kernel/kgdb.c

## Purpose
Supplies the MicroBlaze architecture adapter for KGDB.

## Important APIs/Data Structures
Implements `pt_regs_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `microblaze_kgdb_break()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_set_pc()`, `kgdb_arch_handle_exception()`, `kgdb_arch_init()`, and `kgdb_arch_exit()`. The static `struct pvr_s pvr` caches immutable PVR values, and `arch_kgdb_ops` defines the breakpoint instruction bytes.

## Control Flow
The register-conversion helpers translate between `struct pt_regs` layout and the GDB register array, including special registers and cached PVR words. `microblaze_kgdb_break()` forwards to `kgdb_handle_exception()` and skips over the breakpoint instruction when appropriate. The exception handler only implements the `c` packet to continue at an optional address. Initialization fills the cached PVR structure.

## Dependencies
Depends on KGDB core APIs, cacheflush headers, register offsets, and PVR access from `pvr.c`.

## Integration Points
Used by generic KGDB when a breakpoint trap arrives via the architecture entry/exception paths.

## Risks
Most special registers are read-only from the debugger’s perspective, and support is intentionally narrow. Comments note untested behavior for sleeping-thread register export.

## Test/Build Signals
Build signal is `arch_kgdb_ops` with endian-specific breakpoint bytes. Runtime signal is debugger attach/continue behavior through `microblaze_kgdb_break()`.
