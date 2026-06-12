# Research: sources/linux/arch/um/os-Linux/registers.c

## Purpose
- Reads a traced child's initial register file and publishes safe copies for later SKAS setup.

## Important APIs/Data Structures
- Notable file-scope state: `unsigned long exec_regs[MAX_REG_NR];`, `unsigned long *exec_fp_regs;`.

## Control Flow
- `init_pid_registers()` ptraces the traced child once to snapshot its general and floating-point registers into global arrays used by later startup code.
- `get_safe_registers()` returns copies of those saved arrays rather than re-reading a live traced task.

## Dependencies
- Direct includes reference: `<errno.h>`, `<string.h>`, `<sys/ptrace.h>`, `<sysdep/ptrace.h>`, `<sysdep/ptrace_user.h>`, `<registers.h>`, `<stdlib.h>`.
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.

## Test/Build Signals
- The file is 43 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
