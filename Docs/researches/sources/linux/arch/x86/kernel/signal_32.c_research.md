# Research: sources/linux/arch/x86/kernel/signal_32.c

## Purpose
Implements 32-bit and IA32-compat x86 signal frame creation and sigreturn handling. It translates between kernel register/FPU state and the legacy 32-bit user ABI, including old non-RT and RT signal frames.

## Important APIs and Data Structures
- `ia32_restore_sigcontext()` restores 32-bit register state from user memory.
- `SYSCALL32_DEFINE0(sigreturn)` and `SYSCALL32_DEFINE0(rt_sigreturn)` implement legacy return paths.
- `ia32_setup_frame()` and `ia32_setup_rt_frame()` build old-style and realtime frames.
- `sigcontext_32`, `sigframe_ia32`, and `rt_sigframe_ia32` define the user ABI layout.
- `reload_segments()` and `fixup_rpl()` maintain segment-register correctness.

## Control Flow
On sigreturn, the code validates the frame address, restores the blocked signal mask, copies in the saved sigcontext, forces CPL3 on `CS`/`SS`, restores FPU state, and optionally restores altstack state for RT returns. On signal delivery, `get_sigframe()` from the common layer chooses the stack location, then this file writes signal number, sigcontext, saved mask, restorer address, and the historical `int $0x80` trampoline marker used by debuggers. Register setup then points execution at the user handler with the expected 32-bit calling convention and user segments.

## Dependencies
Depends on common signal helpers in `signal.c`, x86 FPU signal save/restore, vdso symbols for sigreturn trampolines, segment-load helpers, compat signal types, and vm86/smap-related architecture support.

## Integration Points
Selected by `signal.c` whenever the interrupted task uses the 32-bit ABI, whether on native x86_32 or IA32 emulation. It also interacts with debugger expectations by preserving legacy retcode markers in the frame.

## Risks
This code preserves long-lived ABI quirks, including segment semantics and debugger-visible trampoline bytes. Any frame-layout change is effectively forbidden. Segment restoration is especially fragile because bad selectors can fault during return, and compatibility-mode edge cases differ between native 32-bit and IA32 emulation.

## Test/Build Signals
Coverage comes from 32-bit userspace signal delivery, sigaltstack, realtime signals, ptrace, and debugger interaction on both native x86_32 and compat mode. Build paths depend on `CONFIG_X86_32` and `CONFIG_IA32_EMULATION`.
