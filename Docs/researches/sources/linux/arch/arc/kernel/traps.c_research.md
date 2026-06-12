# Research: sources/linux/arch/arc/kernel/traps.c

## Purpose
Implements ARC non-MMU trap and exception front-ends, translating hardware exception causes into kernel fixups, fatal diagnostics, or user-visible signals.

## Important APIs/Data Structures
- `die()` is the terminal kernel-fault path and delegates diagnostics to `show_kernel_fault_diag()`.
- `unhandled_exception()` centralizes user-signal delivery versus kernel fixup-or-die behavior.
- `DO_ERROR_INFO(...)` generates small entry handlers such as `do_privilege_fault()` and `do_misaligned_error()`.

## Control Flow
- Most exception vectors call generated `DO_ERROR_INFO` handlers, which forward to `unhandled_exception()`.
- User faults store `thread.fault_address` and raise `force_sig_fault()`.
- Kernel faults first try `fixup_exception()` for extable recovery; otherwise they terminate through `die()`.
- Specialized handlers branch to misaligned emulation, kprobes/kgdb trap routing, or `abort()`'s `trap_s 5`.

## Dependencies
- Depends on `arch/arc/mm/extable.c` for kernel fault fixups.
- Uses `unaligned.h` and `misaligned_fixup()` for software emulation.
- Integrates with kprobes, kgdb, and generic signal/ptrace infrastructure.

## Integration Points
- Called directly from low-level exception entry code.
- Shares diagnostics with `troubleshoot.c` through `show_kernel_fault_diag()`.
- Cooperates with user-copy fixups via extable search.

## Risks
- Kernel/user-mode distinction is critical; a bad `user_mode(regs)` decision changes a signal into a panic path or vice versa.
- Misaligned emulation fallback must stay aligned with decoder behavior in `unaligned.c`.
- Trap parameter decoding for `TRAP_S` is policy-heavy and can drift from debugger/probe expectations.

## Test/Build Signals
- Runtime signals include correct SIGILL/SIGBUS/SIGSEGV delivery and successful kernel extable recovery for copy faults.
- Kprobe/kgdb workflows exercise `do_insterror_or_kprobe()` and `do_non_swi_trap()`.
- Link-time coupling to `show_kernel_fault_diag()`, `fixup_exception()`, and `misaligned_fixup()` provides basic build validation.
