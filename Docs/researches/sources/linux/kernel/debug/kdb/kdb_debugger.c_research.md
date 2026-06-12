# Research: sources/linux/kernel/debug/kdb/kdb_debugger.c

## Purpose
`kdb_debugger.c` is the bridge between KGDB's low-level trap/debugger state and the KDB command shell. It classifies the reason for debugger entry, prepares KDB-global current CPU/task/register state, removes and reinstalls KDB breakpoints around the interactive session, and translates selected KDB exit commands back into KGDB events.

## Important APIs and Data Structures
- `kdb_poll_funcs[]` and `kdb_poll_idx` expose the polling input function table used by KDB console I/O. Slot 0 is `dbg_io_get_char`; additional slots can be filled by keyboard or platform pollers.
- `kdb_common_init_state(struct kgdb_state *ks)` copies KGDB active CPU, task, and saved register pointers into `kdb_initial_cpu`, `kdb_current_task`, and `kdb_current_regs`.
- `kdb_common_deinit_state()` clears those KDB globals on exit.
- `kdb_stub(struct kgdb_state *ks)` is the core KGDB callback that runs KDB.
- `kdb_gdb_state_pass(char *buf)` forwards remote protocol strings to `gdbstub_state()` using the currently active `kgdb_state`.

## Control Flow
KGDB enters `kdb_stub()` with a populated `kgdb_state`. The function derives a `kdb_reason_t` from reentry state, breakpoint address match, keyboard breakpoint setup, NMI/oops markers, and single-step traps. It clears KGDB transition state, initializes KDB state, removes installed KDB breakpoints, enables pager state, and marks catastrophic sessions for oops or unresponsive CPUs. Unless it is consuming the single step used to re-install a software breakpoint, it invokes `kdb_main_loop()`.

After `kdb_main_loop()` returns, the function clears the temporary KDB state, handles `KDB_CMD_KGDB` by passing control to the KGDB remote stub, reinstalls breakpoints, chooses continue versus single-step state for the gdbstub, and maps `KDB_CMD_CPU` into `DBG_SWITCH_CPU_EVENT` with `KDB_STATE_REENTRY` set.

## Dependencies
This file depends on KGDB internals from `linux/kgdb.h` and `../debug_core.h`, KDB declarations from `linux/kdb.h` and `kdb_private.h`, breakpoint state from `kdb_breakpoints`, and architecture hooks such as `kgdb_arch_pc()` and `kgdb_arch_set_pc()`. It also uses CPU/NMI state helpers and `kgdb_info[]`.

## Integration Points
KDB enters through KGDB's debugger callback model and exits by returning KGDB event codes such as `DBG_PASS_EVENT` or `DBG_SWITCH_CPU_EVENT`. The file integrates with `kdb_main.c` through `kdb_main_loop()`, with breakpoint code through `kdb_bp_remove()` and `kdb_bp_install()`, and with console I/O through exported poll function state.

## Risks
Reason classification is sensitive to instruction pointer adjustment around software breakpoints; setting the wrong PC can repeat or skip a breakpoint. Catastrophic state is inferred from unresponsive CPUs and oops paths, so continuation semantics depend on all CPUs updating `kgdb_info[].enter_kgdb`. `kdb_ks` is a single global pointer and is only safe under the debugger's single-master assumptions.

## Test/Build Signals
Build coverage requires `CONFIG_KGDB_KDB`. Runtime signals include entering KDB through breakpoints, keyboard/NMI/oops paths, switching CPUs, continuing with `go`, single-stepping, and transitioning to KGDB via the `kgdb` command or remote protocol detection.
