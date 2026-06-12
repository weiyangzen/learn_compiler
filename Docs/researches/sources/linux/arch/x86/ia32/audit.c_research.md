# Research: sources/linux/arch/x86/ia32/audit.c

## Purpose
This file provides the syscall-audit classification tables and syscall-category helper for x86 IA32 compatibility syscalls.

## Important APIs/Data Structures
- Arrays `ia32_dir_class`, `ia32_chattr_class`, `ia32_write_class`, `ia32_read_class`, and `ia32_signal_class` are populated from generic audit include fragments and terminated by `~0U`.
- `ia32_classify_syscall(unsigned syscall)` maps selected syscall numbers to special audit classes such as `AUDITSC_OPEN`, `AUDITSC_EXECVE`, and `AUDITSC_SOCKETCALL`.

## Control Flow
- The class arrays are static data consumed by the audit subsystem.
- The classifier uses a switch on 32-bit compat syscall numbers and falls back to `AUDITSC_COMPAT`.

## Dependencies
- Depends on generic audit class include fragments and 32-bit syscall number definitions from `<asm/unistd_32.h>`.

## Integration Points
- Used by the Linux audit subsystem when compat IA32 syscalls are executed on x86-64 kernels with IA32 emulation.

## Risks
- The mapping must stay aligned with the 32-bit syscall table; missing or stale mappings reduce audit specificity.
- The include-generated class lists inherit changes from generic audit fragments.

## Test/Build Signals
- Runtime signals come from audit records for compat syscalls being classified into the expected categories.
- Build success confirms the syscall-number and audit-header contracts still line up.
