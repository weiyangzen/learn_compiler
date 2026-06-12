# Research: sources/linux/arch/powerpc/kernel/head_32.h

## Purpose
This header defines macro-based 32-bit powerpc exception-entry templates used by head/boot assembly. It does not provide a standalone translation unit; instead it codifies the stack-frame contract, SPR scratch usage, MMU re-entry sequence, syscall entry flow, and helper boilerplate that concrete exception-vector files expand.

## Important APIs/Data Structures
- `EXCEPTION_PROLOG`, split into `EXCEPTION_PROLOG_0`, `_1`, and `_2`, is the core macro for exception entry.
- `COMMON_EXCEPTION_PROLOG_END` finishes construction of the interrupt frame and sets up the `pt_regs`-compatible state.
- `prepare_transfer_to_handler` handles additional transition work for Book3S 32-bit, including optional KUEP locking.
- `SYSCALL_ENTRY` defines the common syscall vector transition into `transfer_to_syscall`.
- `START_EXCEPTION` and `EXCEPTION` are convenience macros for placing a vector and wiring it to a handler.
- The main data structures are implicit: per-thread scratch storage in `thread_struct`, the interrupt frame layout defined by `ptrace.h`, and SPRG scratch registers holding thread/stack pointers.

## Control Flow
- `EXCEPTION_PROLOG_0` snapshots scratch GPRs, loads the current thread pointer from `SPRN_SPRG_THREAD`, optionally captures DAR/DSISR, stores SRR0/SRR1 into the thread area, saves CR, and determines user-vs-kernel origin from `MSR_PR`.
- `EXCEPTION_PROLOG_1` chooses a kernel or per-task interrupt stack and includes a VMAP stack overflow branch when enabled.
- `EXCEPTION_PROLOG_2` reenables the MMU by writing a kernel MSR into SRR1, points SRR0 at the local `_virt` continuation label, executes `rfi`, then saves the remaining live state in virtual mode and completes the interrupt frame.
- `COMMON_EXCEPTION_PROLOG_END` stores the trap number, frame marker, GPRs, NIP/MSR/CTR/XER, and prepares `r3` as the `pt_regs` pointer expected by C handlers.
- `SYSCALL_ENTRY` performs a specialized version of the same transition for system calls, ending in a branch to `transfer_to_syscall`.
- `vmap_stack_overflow_exception` provides a dedicated fallback path that swaps to an emergency context and calls `stack_overflow_exception`.

## Dependencies
- Requires `asm/ptrace.h` for frame markers and offsets.
- Assumes macros like `SAVE_GPRS`, `SAVE_NVGPRS`, `tovirt`, and `LOAD_REG_IMMEDIATE` are already defined by surrounding assembly headers.
- Depends on KVM, VMAP stack, KUEP, and CPU-family configuration symbols to specialize the generated entry code.

## Integration Points
- This header is consumed by 32-bit boot/exception assembly files rather than invoked directly from C.
- It defines the exact register-frame shape consumed by common C exception handlers and syscall code.
- KVM integration is visible in `START_EXCEPTION` through `DO_KVM`, and Book3S security integration is visible in `prepare_transfer_to_handler`.

## Risks
- These macros are contract code: any offset or saved-register mismatch can break every 32-bit exception path at once.
- Because the MMU transition is staged through SRR0/SRR1 and `rfi`, local label placement and instruction ordering are fragile.
- Conditional logic for VMAP stack, 8xx-specific DAR tagging, and Book3S/KUEP behavior means subtle config-specific regressions are plausible even from small macro edits.

## Test/Build Signals
- Build-time signals come from successful macro expansion in 32-bit head assembly files and matching offset generation from the ptrace/thread headers.
- Runtime signals would be correct exception delivery from both user and kernel mode, functional syscalls, and proper emergency handling on VMAP stack overflow.
- Because the file is header-only assembly, most failures surface as early boot or immediate trap-handling breakage rather than isolated unit-test failures.

