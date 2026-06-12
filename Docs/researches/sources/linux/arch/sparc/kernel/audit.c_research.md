# Research: sources/linux/arch/sparc/kernel/audit.c

## Purpose
Implements SPARC audit syscall classification and registers syscall classes with the generic Linux audit subsystem.

## Important APIs/Data Structures
- Static class tables `dir_class`, `read_class`, `write_class`, `chattr_class`, and `signal_class` are populated from `asm-generic/audit_*.h` include lists.
- `audit_classify_arch()` distinguishes the compat SPARC audit architecture when `CONFIG_COMPAT` is enabled.
- `audit_classify_syscall()` maps specific syscall numbers to special audit classes and delegates compat classification to `sparc32_classify_syscall()`.
- `audit_classes_init()` registers both native and compat syscall classes via `audit_register_class()` and runs at `__initcall` time.

## Control Flow
During init, the file registers the audit class tables. Later, when audit needs to classify an architecture or syscall, it calls the exported classifier functions, which special-case open/openat/socketcall/execve/openat2 and otherwise return native or compat defaults.

## Dependencies
Depends on the generic audit subsystem, SPARC syscall-number headers, and `compat_audit.c` when compatibility support is enabled.

## Integration Points
Hooks the SPARC architecture into Linux audit reporting, including 32-bit-on-64-bit compat syscall handling.

## Risks
Classification drift is the main risk: if syscall tables evolve and these switch statements or include-derived classes are not kept in sync, audit logs can misclassify operations. Compat handling also depends on the separate `sparc32_*` arrays existing and matching the 32-bit syscall ABI.

## Test/Build Signals
Build signal is `audit.o` selected under `CONFIG_AUDIT` and `compat_audit.o` under `CONFIG_COMPAT`. Runtime signal is correct audit event classing for SPARC syscalls.
