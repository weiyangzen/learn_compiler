# Research: sources/linux/arch/um/os-Linux/start_up.c

## Purpose
- Performs early host capability checks for ptrace, sysemu, seccomp, and coredump limits before full UML startup.

## Important APIs/Data Structures
- Notable file-scope state: `extern unsigned long host_fp_size;`, `extern unsigned long exec_regs[MAX_REG_NR];`, `extern unsigned long *exec_fp_regs;`, `__initdata static struct stub_data *seccomp_test_stub_data;`, `static int seccomp_config __initdata;`.

## Control Flow
- `check_ptrace()` and `check_sysemu()` fork a traced child, manipulate its syscall state through ptrace, and fail hard if the host cannot support UML's expectations.
- `init_seccomp()` installs a test filter and records the signal-frame context offset, while later setup code validates coredump limits and optional seccomp policy selection.

## Dependencies
- Direct includes reference: `<stdio.h>`, `<stdlib.h>`, `<stdarg.h>`, `<unistd.h>`, `<errno.h>`, `<fcntl.h>`, `<sched.h>`, `<signal.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- These checks are host-kernel dependent. A subtle ptrace or seccomp ABI change can break UML very early and only reproduce on specific hosts.
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 495 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
- Boot logs should show the ptrace, sysemu, and seccomp capability checks succeeding rather than aborting early with `missing` or fatal diagnostics.
