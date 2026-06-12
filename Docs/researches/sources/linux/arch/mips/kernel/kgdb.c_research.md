# Research: sources/linux/arch/mips/kernel/kgdb.c

## Purpose
This file provides MIPS architecture support for KGDB. It maps trap types to Unix signals, exposes the MIPS register set to GDB, handles breakpoint traps, and registers a die notifier that routes eligible kernel exceptions into the debugger.

## Important APIs/Data Structures
- `hard_trap_info[]` maps MIPS exception codes to signals.
- `dbg_reg_def[]` describes the GDB-visible register file, including general registers, CP0 state, and FPU registers.
- Core entry points are `dbg_set_reg()`, `dbg_get_reg()`, `kgdb_arch_handle_exception()`, `kgdb_arch_init()`, and `kgdb_arch_exit()`.
- `kgdb_notifier` connects the architecture layer to the kernel die notifier chain.

## Control Flow
- On an eligible kernel exception, `kgdb_mips_notify()` filters out user-mode traps and kprobe page-fault cases, optionally calls `kgdb_nmicallback()`, and hands the exception to `kgdb_handle_exception()`.
- Breakpoint setup uses `arch_kgdb_breakpoint()`, which emits a literal `break` instruction at `breakinst`.
- Register access for GDB packets routes through `dbg_get_reg()` and `dbg_set_reg()`, with special save/restore handling for the current task's FPU state.
- `kgdb_arch_handle_exception()` currently only implements the `c` command to continue, optionally with a new PC.

## Dependencies
- Depends on generic KGDB interfaces from `<linux/kgdb.h>` and the die notifier framework.
- Uses MIPS trap register layout, FPU save/restore helpers, and task thread structures from arch headers.

## Integration Points
- Integrates with the kernel's global exception path via `register_die_notifier()`.
- Shares trap space with kprobes and must coexist with their notifier ordering and page-fault handling.

## Risks
- Debugger entry occurs in exception context; mistakes in notifier filtering or register marshaling can deadlock or corrupt fault handling.
- FPU register access is conditional on CU1 state and current-task ownership, so partial register visibility is possible by design.

## Test/Build Signals
- Build-time hooks are `kgdb_arch_init()` / `kgdb_arch_exit()` and optional `CONFIG_KGDB_LOW_LEVEL_TRAP`.
- Runtime validation requires breakpoint entry, register inspection/modification, continue-with-new-PC behavior, and coexistence with kprobes-enabled kernels.
