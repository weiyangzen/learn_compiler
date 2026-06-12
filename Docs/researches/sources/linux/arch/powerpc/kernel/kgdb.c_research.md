# Research: sources/linux/arch/powerpc/kernel/kgdb.c

## Purpose
This file implements the PowerPC KGDB architecture backend. It maps trap types to signals, connects KGDB into the architecture debugger hooks, exposes register layout to GDB, and supports software breakpoints plus single-step handling.

## Important APIs/data structures
- Trap map: `hard_trap_info`, `computeSignal`.
- Debugger entry hooks: `kgdb_skipexception`, `kgdb_debugger_ipi`, `kgdb_roundup_cpus`, `kgdb_debugger`, `kgdb_handle_breakpoint`, `kgdb_singlestep`, `kgdb_iabr_match`, `kgdb_break_match`.
- Register serialization: `sleeping_thread_to_gdb_regs`, `dbg_reg_def`, `dbg_get_reg`, `dbg_set_reg`, `kgdb_arch_set_pc`.
- GDB command handling: `kgdb_arch_handle_exception`.
- Breakpoint patching: `kgdb_arch_set_breakpoint`, `kgdb_arch_remove_breakpoint`.
- Hook installation/removal: `kgdb_arch_init`, `kgdb_arch_exit`.

## Control flow
- `computeSignal` translates PowerPC trap vectors into GDB-visible signal numbers.
- Breakpoint, single-step, IABR, and debug-IPI hooks reject user-mode traps and otherwise forward control into `kgdb_handle_exception`.
- `sleeping_thread_to_gdb_regs` marshals a blocked task’s saved register state into the GDB remote layout.
- `dbg_get_reg` and `dbg_set_reg` expose or mutate individual registers, including SPE EVR state on applicable 85xx builds.
- `kgdb_arch_handle_exception` parses `c`/`s` remote commands, optionally updates PC, and arms either DBCR0-based or MSR_SE-based single stepping.
- Breakpoint install/remove uses text patching to replace kernel instructions with `BREAK_INSTR` and later restore the saved opcode.
- `kgdb_arch_init` swaps the architecture’s debugger hook pointers over to KGDB handlers; `kgdb_arch_exit` restores the originals.

## Dependencies
- Generic KGDB core, kdebug hook infrastructure, and text patching.
- PowerPC debug register definitions from `asm/debug.h`.
- Optional SMP and SPE support.

## Integration points
- Hooks into the architecture-wide `__debugger*` callbacks used by trap handling.
- Exposes register state and breakpoint semantics to the generic KGDB remote stub.
- Uses patching helpers shared with other runtime code modification features.

## Risks
- Hook replacement is global; partial initialization or mismatched teardown would affect all debug exceptions.
- Register-layout definitions must stay synchronized with both `pt_regs` and GDB expectations.
- Single-step logic differs depending on debug-register availability, increasing configuration variance.

## Test/build signals
- Important build gates include `CONFIG_SMP`, `CONFIG_BOOKE`, `CONFIG_PPC_85xx`, `CONFIG_SPE`, `CONFIG_PPC_ADV_DEBUG_REGS`.
- Runtime signals are successful remote breakpoints, single-step, register access, and CPU roundup behavior in KGDB sessions.
- No file-local tests are present.
