# Research: sources/linux/arch/x86/kernel/signal_64.c

## Purpose
Implements 64-bit and x32-specific signal frame setup and sigreturn handling. It serializes the x86-64 user register state, enforces valid `SS` semantics on return, and adapts siginfo/ucontext details for x32 compatibility.

## Important APIs and Data Structures
- `restore_sigcontext()` restores general registers, flags, `CS`/`SS`, and FPU state.
- `x64_setup_rt_frame()` builds the native 64-bit realtime frame.
- `SYSCALL_DEFINE0(rt_sigreturn)` is the 64-bit sigreturn path.
- `x32_setup_rt_frame()` and `COMPAT_SYSCALL_DEFINE0(x32_rt_sigreturn)` implement x32 handling.
- `frame_uc_flags()` computes `ucontext` flags such as `UC_FP_XSTATE` and `UC_STRICT_RESTORE_SS`.

## Control Flow
Native delivery requires `SA_RESTORER`, allocates the frame via `get_sigframe()`, writes `ucontext`, altstack, sigcontext, mask, and optional siginfo, then programs handler arguments in the 64-bit calling convention and normalizes `CS`/`SS`. Sigreturn validates the frame, restores the mask and altstack, rebuilds registers from `sigcontext`, repairs `SS` for non-strict legacy contexts when needed, and restores the shadow stack token if CET is active. The x32 path mirrors the same flow but writes compat-shaped siginfo and x32 frame layouts.

## Dependencies
Uses the common x86 signal layer, FPU signal save/restore, altstack helpers, syscall restart logic, CET shadow stack hooks, and compat siginfo conversion support.

## Integration Points
Called from `signal.c` for native 64-bit tasks and x32 tasks. The x32 helper `copy_siginfo_to_user32()` is part of the broader compat ABI bridge. It also depends on `shstk.c` for CET-aware signal delivery and return.

## Risks
Signal ABI stability is strict, and the `SS` restoration logic exists specifically to preserve compatibility with older user software like DOSEMU and CRIU. The x32 path adds another ABI variant with different siginfo encoding, increasing the chance of subtle layout regressions. CET coupling means sigreturn correctness now also depends on shadow-stack state.

## Test/Build Signals
Runtime signals include successful 64-bit and x32 signal delivery/return, correct siginfo contents, altstack handling, and CET-enabled sigreturn. Build/runtime coverage depends on `CONFIG_X86_X32_ABI`, XSAVE support, and `SA_RESTORER`-using userland.
