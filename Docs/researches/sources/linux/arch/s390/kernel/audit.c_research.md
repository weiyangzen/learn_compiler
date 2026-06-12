# Research: sources/linux/arch/s390/kernel/audit.c

## Purpose
This file provides the s390 audit syscall-classification hooks and registers the architecture’s syscall classes with the generic audit subsystem.

## Important APIs/data structures
The important data sets are the static syscall-class arrays `dir_class`, `read_class`, `write_class`, `chattr_class`, and `signal_class`, each populated from generic include fragments and terminated with `~0U`. The exported entry points are `audit_classify_arch(int arch)` and `audit_classify_syscall(int abi, unsigned syscall)`. Initialization happens in `audit_classes_init()`.

## Control flow
At init time, `audit_classes_init()` registers the five syscall-class arrays with the audit subsystem. At runtime, audit uses `audit_classify_syscall()` to special-case a handful of syscalls (`open`, `openat`, `socketcall`, `execve`, `openat2`) and otherwise falls back to `AUDITSC_NATIVE`. `audit_classify_arch()` always returns `0` here, leaving arch classification minimal.

## Dependencies
It depends on `<linux/audit.h>`, `<linux/init.h>`, `<linux/types.h>`, `asm/unistd.h`, and the generic audit class include fragments.

## Integration points
This file plugs directly into Linux audit on s390, affecting audit rule matching and event categorization for syscall logging.

## Risks
The classification logic is intentionally sparse, so missing syscall special-cases can affect audit policy precision. The class arrays are also generated from generic include snippets, so any change there implicitly changes s390 behavior.

## Test/build signals
The file has no standalone tests. Build confidence comes from successful linkage with audit enabled. Runtime signals are correct audit rule matching and expected syscall-class tagging in audit logs.
