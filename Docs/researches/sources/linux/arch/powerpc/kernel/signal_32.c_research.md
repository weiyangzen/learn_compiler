# Research: sources/linux/arch/powerpc/kernel/signal_32.c

## Purpose
This file implements 32-bit PowerPC signal delivery and signal return, including compat mode on PPC64. It defines the exact 32-bit signal-frame layouts, saves and restores register state, handles transactional-memory contexts, and exposes the related signal/context syscalls.

## Important APIs/Data Structures
- Frame layouts `struct sigframe` and `struct rt_sigframe`.
- Register save/restore helpers: `prepare_save_user_regs()`, `prepare_save_tm_user_regs()`, `restore_user_regs()`, and `restore_tm_user_regs()`.
- Delivery paths `handle_signal32()` and `handle_rt_signal32()`.
- Context/syscall interfaces `swapcontext`, `rt_sigreturn`, `sigreturn`, and `debug_setcontext`.
- `get_min_sigframe_size_32()`: ABI sizing helper used by common code.

## Control Flow
- Signal delivery starts with `handle_signal32()` or `handle_rt_signal32()`, which compute the frame address, flush live register files into thread state, write `sigcontext`/`ucontext` and register state to user memory, install either a VDSO trampoline or fallback sigreturn instructions, and update registers so execution enters the user handler.
- Save helpers decide whether to store basic state or both checkpointed and speculative TM state depending on `MSR_TM_ACTIVE(msr)`.
- `do_setcontext()` and `do_setcontext_tm()` read back user-provided contexts, restore blocked signals, and rebuild architectural state in `pt_regs` and the thread structure.
- `rt_sigreturn` and `sigreturn` validate the user frame, cancel any restarted syscall, optionally restore transactional state, restore altstack/sigmask, and mark the task for full register restore on return to user mode.

## Dependencies
- Common helpers from `signal.c` and `signal.h`.
- User access, VDSO trampoline symbols, TM helpers, Altivec/VSX/SPE save-restore support, and PowerPC syscall definitions.
- Compat pointer conversion support on PPC64.

## Integration Points
- `signal.c` dispatches 32-bit tasks here for both normal and SA_SIGINFO handlers.
- Syscall entry code reaches the defined `sigreturn`, `rt_sigreturn`, `swapcontext`, and `debug_setcontext` implementations.
- The user-space ABI for 32-bit PowerPC signal frames is encoded directly in the structures and save/restore ordering here.

## Risks
- User-memory faults during partial restore can corrupt register state and force SIGSEGV.
- Compat mode mixes 32-bit user pointers with 64-bit kernel register state, so truncation and size validation are critical.
- TM restore is especially delicate because the code must avoid further faulting once TS bits are reinstated.
- Endianness and saved MSR bits directly affect how the handler or sigreturn resumes.

## Test/Build Signals
- Uses `COMPAT_SYSCALL_DEFINE*` on PPC64 and normal `SYSCALL_DEFINE*` on PPC32.
- Feature-dependent save/restore paths compile under `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_VSX`, `CONFIG_ALTIVEC`, and `CONFIG_SPE`.
- There are no focused tests in this file; runtime validation comes from correct signal delivery/return across native and compat 32-bit tasks.
