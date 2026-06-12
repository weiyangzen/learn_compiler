# Research: sources/linux/arch/um/kernel/skas/stub.c

## Purpose
- Implements the tiny in-stub syscall dispatcher that runs inside the traced userspace helper mapping.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- The stub-side assembly entry sections funnel into `syscall_handler()`, which decodes a compact fd map and services a constrained syscall set without libc.
- The handler uses futex and socket primitives directly because it runs in a stripped-down traced context where normal kernel helpers are unavailable.

## Dependencies
- Direct includes reference: `<sysdep/stub.h>`, `<linux/futex.h>`, `<sys/socket.h>`, `<errno.h>`.
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 181 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
