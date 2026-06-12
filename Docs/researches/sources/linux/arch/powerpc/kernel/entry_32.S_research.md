# Research: sources/linux/arch/powerpc/kernel/entry_32.S

## Purpose
Implements core 32-bit PowerPC syscall entry/exit, interrupt return, kernel-thread start, KUEP segment switching, and BookE critical/debug/mcheck exception return paths.

## Important APIs/data structures
- Major labels: `prepare_transfer_to_handler`, `transfer_to_syscall`, `ret_from_syscall`, `syscall_exit_finish`, `fast_exception_return`, `interrupt_return`, `ret_from_crit_exc`, `ret_from_debug_exc`, and `ret_from_mcheck_exc`.
- KUEP helpers `__kuep_lock` and `__kuep_unlock`.
- Uses the stack frame layout from `asm-offsets.h` and thread flags such as `_TLF_NAPPING` and `_TLF_SLEEPING`.

## Control flow
- `transfer_to_syscall` saves register state into an interrupt frame, switches to the kernel thread context, optionally locks KUEP, and calls `system_call_exception`.
- `ret_from_syscall` invokes `syscall_exit_prepare`, handles optional 44x icache flush, unlocks KUEP, restores SRR0/SRR1 and registers, and returns with `rfi`.
- `fast_exception_return` handles minimal restore for exception paths that already have the target NIP/MSR in registers, with a fallback to `unrecoverable_exception` when RI is clear.
- `interrupt_return` distinguishes user vs kernel exit, runs the corresponding preparation helper, clears reservations, restores GPRs/NVGPRs, and handles emulated stack-store corner cases.
- BookE-specific return macros rebuild special SRR/MMU register state and use `rfci/rfdi/rfmci` for critical, debug, and machine-check exits.

## Dependencies
- Depends on numerous architecture headers for register offsets, feature fixups, barriers, KUEP macros, and exception-return instructions.
- Calls into C helpers like `system_call_exception`, `syscall_exit_prepare`, `interrupt_exit_user_prepare`, and `interrupt_exit_kernel_prepare`.

## Integration points
- This is central low-level control-transfer code for 32-bit Book3S and BookE kernels.
- Cooperates with CPU feature fixups and power-save code (`power_save_ppc32_restore`) as part of return-from-interrupt logic.

## Risks
- Stack frame and SPR restore ordering is extremely fragile; any offset drift breaks exception returns catastrophically.
- Reservation clearing, KUEP transitions, and emulated `stwu` handling are subtle correctness points for user/kernel isolation and interrupted load-store emulation.

## Test/build signals
- Build signal is successful assembly for the relevant 32-bit configs, including optional KUEP and BookE sections.
- Runtime signals include working syscalls, clean interrupt returns, kernel-thread startup, and correct recovery from critical/debug/mcheck exceptions.
