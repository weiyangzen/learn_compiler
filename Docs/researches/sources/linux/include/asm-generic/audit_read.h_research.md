# Research: sources/linux/include/asm-generic/audit_read.h

## Purpose
Lists syscall audit-class entries for read-like metadata operations that expose filesystem path or xattr data.

## Important APIs/Data Structures
Conditionally emits syscall numbers for `readlink`, `listxattrat`, `getxattrat`, and `readlinkat` when available.

## Control Flow
Preprocessor checks include only syscall numbers present in the target architecture ABI.

## Dependencies
Depends on `__NR_*` syscall macros and an audit table include context that expects a list of syscall numbers.

## Integration Points
Used by Linux audit classification code to map read-oriented filesystem syscalls into audit classes.

## Risks
New syscall variants must be added to keep audit classification complete. Unavailable syscalls must remain conditional for portability.

## Test/Build Signals
Build across syscall ABIs checks the conditional list. Runtime signal is expected audit matching for readlink and xattr read operations.
