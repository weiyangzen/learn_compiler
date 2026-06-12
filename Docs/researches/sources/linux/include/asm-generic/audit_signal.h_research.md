# Research: sources/linux/include/asm-generic/audit_signal.h

## Purpose
Provides audit syscall-class entries for signal-sending operations in the generic syscall audit setup.

## Important APIs/Data Structures
The file emits the relevant signal syscall number entries defined by the including audit context; it is intentionally small and list-like.

## Control Flow
There is no C runtime flow. Any selection is handled by preprocessor expansion in the audit table generator.

## Dependencies
Depends on architecture syscall-number macros being available before inclusion.

## Integration Points
Included by audit code that groups signal-related syscalls for filtering, logging, or rule matching.

## Risks
Because the file is terse, missing architecture-specific signal syscall variants can silently reduce audit coverage.

## Test/Build Signals
Build signal is successful audit table generation. Runtime signal is audit rules matching signal-send syscalls as expected.
