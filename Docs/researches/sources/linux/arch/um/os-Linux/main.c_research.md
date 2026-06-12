# Research: sources/linux/arch/um/os-Linux/main.c

## Purpose
- Provides the host-process entry point that prepares environment limits, fatal handlers, allocator wrappers, and then jumps into UML init.

## Important APIs/Data Structures
- Relevant macros or build constants: `STACKSIZE`, `UML_LIB_PATH`.

## Control Flow
- `main()` raises stack limits, installs fatal signal exits, fixes the runtime library path, performs early checks, and then calls `linux_main()`.
- The malloc wrappers let UML intercept allocator usage after startup and report out-of-memory or bookkeeping failures in a controlled way.

## Dependencies
- Direct includes reference: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<errno.h>`, `<signal.h>`, `<string.h>`, `<sys/resource.h>`, `<sys/personality.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 265 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
