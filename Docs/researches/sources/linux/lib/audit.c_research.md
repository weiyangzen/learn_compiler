# Research: sources/linux/lib/audit.c

## Purpose
`audit.c` provides generic syscall classification data and helpers for Linux audit. It maps syscall numbers and ABI mode into audit categories and registers audit syscall classes during init.

## Important APIs and Data Structures
- Classification arrays: `dir_class`, `read_class`, `write_class`, `chattr_class`, and `signal_class`.
- Public helpers: `audit_classify_arch()` and `audit_classify_syscall()`.
- Initialization: `audit_classes_init()` registered with `__initcall()`.

## Control Flow
The class arrays are populated by including architecture-generic audit header fragments and terminated with `~0U`. `audit_classify_arch()` reports whether an audit architecture is compatible mode. `audit_classify_syscall()` delegates compatible ABI calls to `audit_classify_compat_syscall()` and otherwise switches on native syscall numbers for open, openat, socketcall, execve/execveat, and openat2.

## Dependencies
The file depends on audit definitions from `linux/audit.h`, init support, native syscall number macros from `asm/unistd.h`, and optional compat audit arrays under `CONFIG_AUDIT_COMPAT_GENERIC`.

## Integration Points
Audit core code calls these helpers when classifying syscall events. `audit_classes_init()` registers class arrays through `audit_register_class()` so audit filters can use class IDs for read/write/dir-write/chattr/signal group matching.

## Risks
- Classification is tied to architecture syscall macro availability; missing or renamed syscall macros change behavior.
- Compat handling requires `compat_audit.c` and `CONFIG_AUDIT_COMPAT_GENERIC` to agree on class arrays and syscall numbers.
- New syscalls need explicit classification if they should not fall through to `AUDITSC_NATIVE`.

## Test/Build Signals
- Build with audit enabled and with/without compat audit support.
- Runtime audit filter tests should verify native and compat classification for open, openat, openat2, execve, execveat, and socketcall where present.
- Init logs or audit filter behavior can confirm class registration occurred.
