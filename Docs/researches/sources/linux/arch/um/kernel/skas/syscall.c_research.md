# Research: sources/linux/arch/um/kernel/skas/syscall.c

## Purpose
- Translates traced UML syscall state into kernel enter/exit handling, seccomp, and ptrace notifications.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `handle_syscall()` reads traced register state, applies seccomp/ptrace policy, advances timing hooks, and then routes the syscall toward normal UML handling.

## Dependencies
- Direct includes reference: `<linux/kernel.h>`, `<linux/ptrace.h>`, `<linux/seccomp.h>`, `<kern_util.h>`, `<sysdep/ptrace.h>`, `<sysdep/ptrace_user.h>`, `<linux/time-internal.h>`, `<asm/syscall.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 74 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
