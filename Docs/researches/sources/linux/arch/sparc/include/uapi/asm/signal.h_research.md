# Research: sources/linux/arch/sparc/include/uapi/asm/signal.h

## Purpose
Defines the SPARC user-visible signal numbers, subcodes, sigset/sigaction layouts, and alternate-signal-stack types.

## Important APIs/Data Structures
- Signal numbers `SIGHUP` through `SIGUSR2`, SPARC-specific numbering for stop/job-control signals, and realtime range `SIGRTMIN`..`SIGRTMAX`.
- Subsignal codes such as `SUBSIG_BADTRAP(t)`, `SUBSIG_FPDISABLED`, `SUBSIG_ALIGNMENT`, and `SUBSIG_PROTECTION`.
- `__new_sigset_t`, `struct sigstack`, `struct __new_sigaction`, `struct __old_sigaction`, and `stack_t` define core signal ABI types.
- Flag/mask constants include `SA_*`, `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`, `MINSIGSTKSZ`, and `SIGSTKSZ`.

## Control Flow
Signals are delivered using these numbering and layout conventions; applications and libc use the exported action/mask structures and constants to install handlers, manipulate masks, and manage alternate stacks.

## Dependencies
Depends on `asm/sigcontext.h`, compiler annotations, `asm-generic/signal-defs.h`, and `asm/posix_types.h`.

## Integration Points
Central UAPI header for signal handling, consumed by libc, ptrace/signal kernel code, and compatibility layers.

## Risks
Very high ABI sensitivity. The header carries both old and new sigset/sigaction views and explicitly aliases flags to historical SunOS semantics, so accidental cleanup could break compatibility.

## Test/Build Signals
Build signal is correct compilation of signal-related user and kernel headers. Runtime validation is correct signal numbering, delivery, and handler installation.
