# Research: sources/linux/include/linux/kgdb.h

## Purpose
This header defines the shared KGDB interface among the core debugger, architecture-specific trap/register code, and I/O transports.

## Important APIs/Data Structures
Breakpoint modeling uses `enum kgdb_bptype`, `enum kgdb_bpstate`, and `struct kgdb_bkpt`. Register metadata uses `struct dbg_reg_def_t`. Architecture hooks include `kgdb_arch_init()`, `kgdb_arch_exit()`, `pt_regs_to_gdb_regs()`, `sleeping_thread_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `kgdb_arch_handle_exception()`, `kgdb_arch_set_pc()`, and optional breakpoint helpers.
`struct kgdb_arch` describes breakpoint instruction bytes and hardware/software breakpoint operations. `struct kgdb_io` defines transport callbacks for read/write/flush/init/deinit and exception pre/post hooks. Core APIs include `kgdb_breakpoint()`, `kgdb_handle_exception()`, `kgdb_register_io_module()`, memory hex conversion helpers, NMI callbacks, and panic/late-init hooks.

## Control Flow
Architecture exception code enters `kgdb_handle_exception()`, which uses architecture register conversion and I/O callbacks to communicate with GDB. SMP roundup/NMI helpers bring other CPUs into a controlled state. Breakpoint set/remove flows go through architecture hooks or `kgdb_arch` operations.

## Dependencies
KGDB depends on linkage/init/atomic primitives, kprobes blacklist support, `asm/kgdb.h` when the architecture provides KGDB, and `CONFIG_KGDB`. Non-KGDB builds provide only minimal stubs for panic/free-init/NMI helpers.

## Integration Points
It integrates with trap handlers, GDB remote protocol packet handling, serial/console debug I/O modules, kprobes blocklists, panic paths, and architecture debug-register support.

## Risks
Debugger entry happens in exception/NMI-like contexts with strict locking and reentrancy constraints. KGDB and kprobes share blocked regions, so instrumentation/debugging overlap must be controlled. I/O callbacks must be safe while the system is stopped or partly stopped.

## Test/Build Signals
Build signals include architecture definitions for breakpoint instruction size and register conversion. Runtime tests should verify breakpoint entry, single-step/continue packets, register read/write, memory conversion, I/O module registration, SMP roundup, and blocklist handling.
