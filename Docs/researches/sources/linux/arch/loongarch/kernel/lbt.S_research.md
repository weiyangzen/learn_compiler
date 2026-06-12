# Research: sources/linux/arch/loongarch/kernel/lbt.S

## Purpose
Provides low-level assembly helpers for saving, restoring, zeroing, and userspace-copying LoongArch Binary Translation (LBT) state, including scratch registers, x86-style flags, and `ftop`.

## Important APIs/data structures
- `_save_lbt()` / `_restore_lbt()` save and restore thread-owned LBT state in `thread_struct`.
- `_init_lbt()` clears hardware LBT state for first use.
- `_save_lbt_context()` / `_restore_lbt_context()` copy LBT state to and from user memory for signal and ptrace style flows.
- `_save_ftop_context()` / `_restore_ftop_context()` expose the floating-top field separately.
- Exception-table wrapped `EX` macro turns faulting user accesses into `-EFAULT`.

## Control flow
- Thread save/restore paths move `$scr0..$scr3` and `eflags` between hardware and task memory using fixed offsets such as `THREAD_SCR0`.
- Context-copy helpers use fault-tolerant stores/loads into user buffers, return `0` on success, and branch to `.L_lbt_fault` on access failure.
- `_restore_ftop_context()` masks the restored value to three bits and uses a jump table of `x86mttop` instructions to program the hardware safely.

## Dependencies
- LoongArch assembly support headers for offsets, register naming, unwind hints, and exception tables.
- Thread-state layout from generated offsets in `<asm/asm-offsets.h>`.
- Callers in `signal.c`, `process.c`, and trap-side first-use restore logic in `traps.c`.

## Integration points
- Exported symbols are consumed by signal context save/restore and by lazy LBT enable/restore paths.
- Fault-to-`-EFAULT` behavior is important for sigreturn robustness and user ABI correctness.
- `STACK_FRAME_NON_STANDARD _restore_ftop_context` marks unusual control flow for unwinding tools.

## Risks
- Offset mismatches with `thread_struct` would silently corrupt task state.
- `ftop` restore depends on the jump table covering all legal values; any ABI expansion would need corresponding assembly changes.
- User-copy helpers intentionally run in sensitive contexts, so fault recovery must remain exact.

## Test/build signals
- Assembled for CPUs/configurations that include LBT support.
- Export visibility (`EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`) indicates active kernel consumers.
- Functional signals are correct LBT preservation across context switches, signals, and ptrace operations.
