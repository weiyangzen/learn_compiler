# Research: sources/linux/arch/parisc/kernel/audit.c

## Purpose
Registers the native PA-RISC audit syscall classes and classifies PA-RISC syscalls for the Linux audit subsystem.

## Important APIs/Data Structures
Key callable interfaces are `audit_classify_arch`, `audit_classify_syscall`, `audit_classes_init`.

## Control Flow
Static syscall-class arrays are assembled from generic audit header fragments, `audit_classify_syscall()` handles a few named syscalls specially before falling back to native or compat classification, and the `__initcall` path registers both native and compat class tables with the audit core.

## Dependencies
Direct dependencies visible in the file include `linux/init.h`, `linux/types.h`, `linux/audit.h`, `asm/unistd.h`, `asm-generic/audit_dir_write.h`, `asm-generic/audit_read.h`, `asm-generic/audit_write.h`, `asm-generic/audit_change_attr.h`, `asm-generic/audit_signal.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The file plugs into the global Linux audit framework by providing PA-RISC-specific classification callbacks and class tables. On compat-enabled kernels it also coordinates with `compat_audit.c` to register the 32-bit syscall classes.

## Risks
The main risk is syscall-number drift. If native or compat syscall tables change without matching updates to the special-case classification or class arrays, audit logs will mislabel operations rather than failing loudly.

## Test/Build Signals
Build-time coverage comes from `CONFIG_AUDIT` on PA-RISC. Runtime signals are correct audit class registration and accurate syscall labeling for open, execve, openat, and compat paths.
