# Research: sources/linux/arch/alpha/kernel/audit.c

## Purpose
Registers Alpha syscall audit classes and maps selected syscall numbers into generic audit categories.

## Important APIs/Data Structures
- Key callable entry points: `audit_classify_arch, audit_classify_syscall, audit_classes_init`.

## Control Flow
- Primary runtime entry points are `audit_classify_arch, audit_classify_syscall, audit_classes_init`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.

## Dependencies
- Includes `linux/init.h`.
- Includes `linux/types.h`.
- Includes `linux/audit.h`.
- Includes `asm/unistd.h`.
- Includes `asm-generic/audit_dir_write.h`.
- Includes `asm-generic/audit_read.h`.
- Includes `asm-generic/audit_write.h`.
- Includes `asm-generic/audit_change_attr.h`.

## Integration Points
- Registers syscall classes with the generic Linux audit framework during initcall execution.

## Risks
- Callers rely on low-level helpers like `audit_classify_arch, audit_classify_syscall, audit_classes_init` behaving exactly as documented by Alpha conventions.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Initcall annotation is a boot-time signal: the code is expected to register itself during kernel startup.
