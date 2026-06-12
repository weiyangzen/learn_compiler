# Research: sources/linux/arch/x86/kernel/audit_64.c

## Purpose
This file provides x86_64 audit syscall classification tables and registration logic. It maps system calls into audit classes such as read, write, directory-write, chattr, signal, and special open/exec buckets, while optionally delegating 32-bit emulation handling to IA32 helpers.

## Important APIs/Data Structures
- Static class arrays: `dir_class`, `read_class`, `write_class`, `chattr_class`, `signal_class`, populated via `asm-generic` include lists and terminated by `~0U`.
- `audit_classify_arch(int arch)`: distinguishes native vs IA32-emulated ABI.
- `audit_classify_syscall(int abi, unsigned syscall)`: classifies selected syscalls into `AUDITSC_OPEN`, `AUDITSC_OPENAT`, `AUDITSC_EXECVE`, `AUDITSC_OPENAT2`, or `AUDITSC_NATIVE`.
- `audit_classes_init()`: registers both native and, if enabled, IA32 audit classes at init time.

## Control Flow
At boot, `audit_classes_init()` runs through `__initcall`. It registers the native class tables unconditionally and the IA32 equivalents when `CONFIG_IA32_EMULATION` is enabled. At runtime, audit code calls `audit_classify_arch()` to decide ABI handling, then `audit_classify_syscall()` to apply special-case classification for common path-sensitive syscalls while falling back to native or IA32 generic classification.

## Dependencies
- Linux audit core APIs from `<linux/audit.h>`.
- x86 syscall number definitions from `<asm/unistd.h>` and audit ABI definitions from `<asm/audit.h>`.
- Optional IA32 classification helpers when `CONFIG_IA32_EMULATION` is enabled.

## Integration Points
- Registers syscall class tables with the audit subsystem through `audit_register_class()`.
- Called by the generic audit path to classify architectures and syscalls on x86_64 systems.

## Risks
- Misclassification affects audit policy matching rather than functional syscall behavior, but that can still create security visibility gaps.
- IA32 emulation support is conditional, so builds without exercising compat mode could miss regressions there.

## Test/Build Signals
- Build signal is successful compilation and registration of the initcall.
- Runtime signals include correct audit rule matching for open/openat/openat2/execve/execveat and correct behavior under IA32 emulation.
