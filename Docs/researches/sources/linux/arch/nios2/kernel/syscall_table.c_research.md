# Research: sources/linux/arch/nios2/kernel/syscall_table.c

## Purpose
This translation unit implements syscall dispatch table construction for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Important macros and constants include `__SYSCALL`, `__SYSCALL_WITH_COMPAT`, `sys_mmap2`, `sys_clone3`.
- The file is built around dependencies from `<linux/syscalls.h>`, `<linux/signal.h>`, `<linux/unistd.h>`, `<asm/syscalls.h>`, `<asm/syscall_table_32.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/syscalls.h>`, `<linux/signal.h>`, `<linux/unistd.h>`, `<asm/syscalls.h>`, `<asm/syscall_table_32.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- It supplies the dispatch table consumed by `sources/linux/arch/nios2/kernel/entry.S` and the syscall prototypes declared in `sources/linux/arch/nios2/include/asm/syscalls.h`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__SYSCALL`, `__SYSCALL_WITH_COMPAT`, `sys_mmap2`, `sys_clone3` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
