# Research: sources/linux/arch/sparc/kernel/kgdb_64.c

## Purpose
This file provides sparc64-specific KGDB support. It translates between Linux `pt_regs`/sleeping thread state and the GDB register file, routes trap `0x172` into the KGDB core, and exposes the arch hooks that let generic KGDB continue, detach, or move the program counter.

## Important APIs and Data Structures
- `pt_regs_to_gdb_regs()` and `gdb_regs_to_pt_regs()` marshal state between SPARC trap frames and the GDB register array layout.
- `sleeping_thread_to_gdb_regs()` reconstructs a stopped task's register view from `thread_info`, kernel stack windows, and `switch_to_pc`/`ret_from_fork`.
- `kgdb_trap()` is the main trap entry for debugger breakpoints on kernel-mode faults.
- `kgdb_arch_handle_exception()` handles debugger commands `'c'`, `'D'`, and `'k'`.
- `smp_kgdb_capture_client()` exists under `CONFIG_SMP` to let another CPU enter KGDB safely.
- `arch_kgdb_ops` publishes the SPARC breakpoint instruction bytes (`ta 0x72`).

## Control Flow
When a breakpoint trap reaches `kgdb_trap()`, the code enters exception context, rejects user-mode traps via `bad_trap()`, flushes register windows with `flushw_all()`, disables local interrupts, and delegates to `kgdb_handle_exception()`. Resume and detach handling comes back through `kgdb_arch_handle_exception()`, which optionally rewrites `tpc`/`tnpc` and skips over the breakpoint instruction if execution stopped at `arch_kgdb_breakpoint`.

Register conversion paths are split by context. Active traps use `pt_regs_to_gdb_regs()` and `gdb_regs_to_pt_regs()`. Sleeping tasks use `sleeping_thread_to_gdb_regs()`, which reconstructs globals, stack pointer, register window locals/ins, and synthetic PC/NPC values from scheduler state.

## Dependencies
- Generic KGDB and notifier infrastructure from `<linux/kgdb.h>` and `<linux/kdebug.h>`.
- SPARC register-window and trap definitions from `<asm/ptrace.h>`, `<asm/kdebug.h>`, and local `kernel.h`.
- `flushw_all()`, `bad_trap()`, `exception_enter()`, and `exception_exit()` from surrounding SPARC trap code.

## Integration Points
- Consumed by the generic KGDB core through `kgdb_arch_*` hooks and `arch_kgdb_ops`.
- Shares the breakpoint encoding with `misctrap.S`, which defines `arch_kgdb_breakpoint`.
- Uses SMP callback entry points when `CONFIG_SMP` is enabled.

## Risks
- Register-window handling is fragile: incorrect `STACK_BIAS`, `CWP`, or frame assumptions would corrupt debugger-visible state.
- `kgdb_trap()` intentionally rejects user-mode stops, so misuse of the trap from user context falls into normal bad-trap handling.
- SMP entry temporarily rewrites `%pstate`; mistakes there can leave interrupts masked or unmasked incorrectly.

## Test/Build Signals
- Built only for SPARC64 KGDB configurations; `smp_kgdb_capture_client()` is gated by `CONFIG_SMP`.
- The file exports no symbols, but generic KGDB expects the `kgdb_arch_*` hooks and `arch_kgdb_ops` definitions to link.
- The implementation clearly depends on the matching trap-side breakpoint stub in `misctrap.S`.
