# Research: sources/linux/arch/arm64/include/asm/compat.h

## Purpose
Defines the AArch32 compatibility ABI types, structures, and task-state predicates used when a 64-bit kernel runs 32-bit userspace.

## Important APIs/Data Structures
- Structs: `compat_stat`, `compat_statfs`.
- Functions and entry points: `is_compat_task`, `is_compat_thread`, `test_thread_flag`, `test_ti_thread_flag`, `compat_arm_syscall`.
- Important macros/constants: `__ASM_COMPAT_H`, `compat_mode_t`, `__compat_uid_t`, `compat_ipc_pid_t`, `compat_statfs`, `COMPAT_UTS_MACHINE`, `compat_user_stack_pointer`, `COMPAT_MINSIGSTKSZ`.

## Control Flow
Control flow is limited to small helpers like `is_compat_task()` and `is_compat_thread()`, plus compile-time branching on `CONFIG_COMPAT`. The rest of the header is ABI layout: compat `stat`, `statfs`, stack-pointer access, and machine strings.

## Dependencies
- Direct header dependencies: `<asm-generic/compat.h>`, `<linux/types.h>`, `<linux/sched.h>`, `<linux/sched/task_stack.h>`.
- Configuration gates visible in this file: `CONFIG_COMPAT`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Consumed by syscall compatibility, signal delivery, ELF loading, and structure translation code for 32-bit tasks.

## Risks
ABI structure drift or wrong endianness layout breaks userspace compatibility in subtle ways that are hard to detect without dedicated compat coverage.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_COMPAT`, so meaningful coverage depends on building the relevant arm64 configurations.
