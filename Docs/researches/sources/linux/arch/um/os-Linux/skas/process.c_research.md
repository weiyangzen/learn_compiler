# Research: sources/linux/arch/um/os-Linux/skas/process.c

## Purpose
- Creates and drives traced SKAS userspace processes, handles traps, and provides thread-switch and reboot paths.

## Important APIs/Data Structures
- Notable file-scope state: `static int stub_exe_fd;`, `extern char *tempdir;`, `int using_seccomp;`, `static int unscheduled_userspace_iterations;`, `extern unsigned long tt_extra_sched_jiffies;`.
- Relevant macros or build constants: `R(n)`, `STUB_SIG_MASK`, `STUB_DONE_MASK`, `CLOSE_RANGE_CLOEXEC`, `STUB_EXE_NAME_TEMPLATE`, `MFD_EXEC`, `INIT_JMP_NEW_THREAD`, `INIT_JMP_CALLBACK`, ....

## Control Flow
- `start_userspace()` creates the traced helper, loads the embedded stub executable, and synchronizes ptrace/seccomp startup with the kernel side.
- `userspace()` handles traps and scheduling transitions for a live helper thread, while the lower section provides thread bootstrap, callback, halt, and reboot longjmp paths.

## Dependencies
- Direct includes reference: `<stdlib.h>`, `<stdbool.h>`, `<unistd.h>`, `<sched.h>`, `<errno.h>`, `<string.h>`, `<fcntl.h>`, `<mem_user.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- Integrates directly with traced helper processes, syscall stubs, and mm context bookkeeping used by SKAS mode.

## Risks
- This file coordinates ptrace, seccomp, temp executable handling, and thread switching; failures can leave orphaned traced processes or wedge scheduler progress.
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 908 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
