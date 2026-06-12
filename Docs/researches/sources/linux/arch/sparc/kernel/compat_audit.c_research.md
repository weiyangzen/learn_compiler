# Research: sources/linux/arch/sparc/kernel/compat_audit.c

## Purpose
Provides 32-bit SPARC audit class tables and syscall classification for compat tasks running on a compat-enabled kernel.

## Important APIs/Data Structures
- Exports arrays `sparc32_dir_class`, `sparc32_chattr_class`, `sparc32_write_class`, `sparc32_read_class`, and `sparc32_signal_class` built from `asm-generic/audit_*.h` includes.
- `sparc32_classify_syscall()` maps a handful of special 32-bit syscall numbers to audit subcategories and returns `AUDITSC_COMPAT` otherwise.

## Control Flow
The file is entirely declarative except for `sparc32_classify_syscall()`. Native audit initialization in `audit.c` registers these arrays when `CONFIG_COMPAT` is enabled and delegates compat syscall classification to this helper.

## Dependencies
Depends on the 32-bit syscall-number view selected by `#define __32bit_syscall_numbers__` before including `<asm/unistd.h>`, plus the generic audit headers.

## Integration Points
Direct support module for `arch/sparc/kernel/audit.c` when 32-bit compatibility is enabled on a 64-bit kernel.

## Risks
If the compat syscall table changes and this helper or the included class lists are not updated, audit logs for compat tasks can be misclassified.

## Test/Build Signals
Build signal is `compat_audit.o` being selected through the Makefile’s `audit--y` path under `CONFIG_COMPAT`. Runtime signal is correct audit classification for 32-bit tasks.
