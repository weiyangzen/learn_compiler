# Research: sources/linux/arch/um/kernel/ptrace.c

## Purpose
- Implements the UML architecture hooks for ptrace register access, syscall tracing, and single-step trap delivery.

## Important APIs/Data Structures
- Relevant macros or build constants: `CREATE_TRACE_POINTS`.

## Control Flow
- `arch_ptrace()` switches on the ptrace request, serving UML register peeks/pokes directly and falling back to generic then subarch-specific handlers when needed.
- `syscall_trace_enter()` audits and emits tracepoints before optionally handing the stop to ptrace, while `syscall_trace_leave()` mirrors the exit path and synthesizes SIGTRAP for single-step tasks.

## Dependencies
- Direct includes reference: `<linux/audit.h>`, `<linux/ptrace.h>`, `<linux/sched.h>`, `<linux/uaccess.h>`, `<asm/ptrace-abi.h>`, `<trace/events/syscalls.h>`.
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 161 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
