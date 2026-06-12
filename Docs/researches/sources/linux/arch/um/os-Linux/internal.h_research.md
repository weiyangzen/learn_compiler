# Research: sources/linux/arch/um/os-Linux/internal.h

## Purpose
- Declares private interfaces shared inside the Linux-host UML support layer.

## Important APIs/Data Structures
- Relevant macros or build constants: `__UM_OS_LINUX_INTERNAL_H`, `IPI_SIGNAL`.

## Control Flow
- The header is declarative: it groups private prototypes, one thread-local signal state export, and the private IPI signal number used by the host SMP layer.

## Dependencies
- Direct includes reference: `<mm_id.h>`, `<stub-data.h>`, `<signal.h>`.
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- Integration is by inclusion: consumers compile against these declarations and pick up any inline fallback behavior.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
