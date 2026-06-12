# Research: sources/linux/include/asm-generic/audit_change_attr.h

## Purpose
Lists syscall audit-class entries for operations that change file attributes, conditionally compiled for syscalls present on an architecture.

## Important APIs/Data Structures
The file emits `__NR_*` syscall numbers such as chmod, chown, fchown, extended attribute removal/set operations, fchownat, fchmodat2, chown32, link, and linkat when those macros exist.

## Control Flow
Preprocessor `#ifdef __NR_*` checks include only syscall numbers supported by the target architecture ABI.

## Dependencies
Depends on syscall-number macros being defined before inclusion by audit classification tables.

## Integration Points
Included by audit syscall-class construction code to classify attribute-changing syscalls for filtering and logging.

## Risks
Missing a syscall from this list can reduce audit coverage. Adding a number unconditionally would break architectures without that syscall.

## Test/Build Signals
Build signal is audit table generation across architectures. Runtime signal is audit rules matching expected attribute-changing syscalls.
