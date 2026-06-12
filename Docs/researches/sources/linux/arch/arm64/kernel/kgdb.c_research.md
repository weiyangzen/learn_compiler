# Research: sources/linux/arch/arm64/kernel/kgdb.c

## Purpose
Provides the arm64 architecture backend for KGDB register access, exception handling, software breakpoint insertion, and single-step coordination.

## Important APIs/Data Structures
Key APIs are `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, `kgdb_arch_init()`, `kgdb_arch_set_breakpoint()`, and `kgdb_arch_remove_breakpoint()`. The central data table is `dbg_reg_def[]`, which maps GDB register numbers to `struct pt_regs` offsets or synthetic zero-filled entries.

## Control Flow
KGDB maps register packets through `dbg_reg_def[]`, special-casing `pstate` width to match the remote protocol. Incoming continue/step packets are parsed by `kgdb_arch_handle_exception()`, which updates PC, enables or rewinds single-step state via debug-monitor helpers, and tracks whether a trap came from a compiled-in breakpoint. Architecture init registers a die notifier and installs breakpoint hooks; breakpoint set/remove patch instructions in place with arm64 text-patching helpers.

## Dependencies
Depends on generic KGDB core, die notifiers, debug monitor single-step helpers, arm64 breakpoint instruction definitions, and safe text patching.

## Integration Points
Bridges generic GDB remote protocol handling to arm64 exception state and debug hardware. It also coexists with other debug-monitor users through the shared trap handlers.

## Risks
Protocol/register-layout mismatches are the main risk, especially the 32-bit `pstate` quirk and zero-filled FP/vector register placeholders. Breakpoint patching must be precise or KGDB will corrupt live text. Interaction with compiled breakpoints requires carefully advancing PC to avoid infinite retraps.

## Test/Build Signals
The file exposes explicit init/exit hooks and returns standard KGDB errors on unsupported packets. It uses `NOKPROBE_SYMBOL` on trap handlers to avoid recursion through kprobes.
