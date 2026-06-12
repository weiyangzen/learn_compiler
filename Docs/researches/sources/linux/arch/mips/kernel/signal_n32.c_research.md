# Research: sources/linux/arch/mips/kernel/signal_n32.c

## Purpose
- Implements realtime signal frame setup and sigreturn for the n32 ABI.
- Supplies an ABI descriptor used by the shared signal core.

## Important APIs/Data Structures
- `struct ucontextn32` and `struct rt_sigframe_n32` define the n32 userspace frame layout.
- `sysn32_rt_sigreturn()` restores signal mask, machine context, and altstack state from an n32 frame.
- `setup_rt_frame_n32()` builds the outgoing n32 realtime frame.
- `struct mips_abi mips_abi_n32` advertises restart number, sigcontext offsets, and `vdso_image_n32`.

## Control Flow
- Signal delivery comes from `signal.c`, which calls `mips_abi_n32.setup_rt_frame`.
- `setup_rt_frame_n32()` allocates the frame with `get_sigframe()`, copies `siginfo`, writes `ucontext`, then updates saved argument/return registers to enter the handler.
- `sysn32_rt_sigreturn()` reads back the converted sigset, restores context through `restore_sigcontext()`, restores altstack state, and tail-jumps to `syscall_exit`.

## Dependencies
- Reuses shared helpers from `signal.c` such as `get_sigframe()`, `setup_sigcontext()`, and `restore_sigcontext()`.
- Depends on compat signal conversion helpers for `compat_siginfo` and sigset translation.

## Integration Points
- Selected through `current->thread.abi` for n32 tasks.
- Uses `vdso_image_n32` offsets to route signal return through the n32 VDSO trampoline.

## Risks
- The mixed 32-bit metadata and native `struct sigcontext` layout make offset accuracy critical.
- Bad sigset conversion or altstack restore failures fall into the badframe path and force `SIGSEGV`.

## Test/Build Signals
- Presence of the exported `mips_abi_n32` descriptor is the primary build signal.
- Runtime signals are successful n32 handler entry/return and correct restart via `__NR_N32_restart_syscall`.
