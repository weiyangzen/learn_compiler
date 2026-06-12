# Research: sources/linux/arch/x86/kernel/signal.c

## Purpose
Provides x86-common signal delivery and syscall-restart logic shared by the ABI-specific signal frame code. It chooses the signal stack, sizes the worst-case frame, coordinates FPU state placement, and mediates signal-vs-restart behavior on return to user mode.

## Important APIs and Data Structures
- `get_sigframe()` is the core stack-selection and frame-placement helper.
- `arch_do_signal_or_restart()` is the main architecture signal/restart hook.
- `handle_signal()` and `setup_rt_frame()` bridge generic signal selection with ABI-specific frame writers.
- `max_frame_size` and `fpu_default_state_size` cache stack-size requirements.
- `sigaltstack_size_valid()` enforces dynamic altstack sizing rules when enabled.

## Control Flow
`get_sigframe()` starts from the interrupted user stack, applies the 64-bit redzone rule, optionally switches to the alternate signal stack, allocates FPU/math frame space, aligns the final stack pointer per ABI, checks for altstack overflow, temporarily relaxes PKRU permissions, and copies FP state. `handle_signal()` then handles syscall restart semantics, debugger single-step cleanup, ABI-specific frame construction, and final register sanitization before entering the user handler. `arch_do_signal_or_restart()` either delivers a queued signal through that path or restarts a pending syscall if no signal is delivered. Early init computes `max_frame_size`, and optional dynamic-sigframe logic validates that `sigaltstack` allocations are large enough for the caller's permitted FPU state.

## Dependencies
Depends on generic signal handling, x86 FPU save/restore code, PKRU support, rseq signal fixups, vdso/vm86 helpers, ABI-specific frame writers in `signal_32.c` and `signal_64.c`, and shadow stack support.

## Integration Points
This file is the orchestration layer between generic signal core code and x86 ABI details. It is called on return-to-user paths and in turn invokes `ia32_setup_*`, `x64_setup_rt_frame()`, or `x32_setup_rt_frame()`. It also coordinates with ptrace/single-step state and CET shadow stack support.

## Risks
Signal handling is ABI-sensitive and extremely stack-layout-sensitive. Mistakes here cause silent corruption, sigreturn failures, or security bugs around altstack overflow and pkey access. The dynamic frame-size rules are also a compatibility compromise: too strict breaks old programs, too loose risks undersized alternate stacks.

## Test/Build Signals
Signals include successful delivery of standard, realtime, altstack, ptrace, and restartable syscalls; correct sigreturn behavior; and expected overflow failures on too-small alternate stacks. Build/runtime paths depend on `CONFIG_IA32_EMULATION`, `CONFIG_X86_X32_ABI`, `CONFIG_DYNAMIC_SIGFRAME`, and CET/pkey/FPU features.
