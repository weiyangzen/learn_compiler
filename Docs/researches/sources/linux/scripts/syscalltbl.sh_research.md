# Research: sources/linux/scripts/syscalltbl.sh

## Purpose
`syscalltbl.sh` generates a syscall dispatch table header from an architecture syscall table.

## Important APIs/Data Structures
It accepts `--abis`, an input table, and an output file. It emits `__SYSCALL`, `__SYSCALL_WITH_COMPAT`, `__SYSCALL_NORETURN`, or `__SYSCALL_COMPAT_NORETURN` macros depending on row columns.

## Control Flow
The script filters decimal syscall rows for selected ABIs, tracks the next expected number, emits `sys_ni_syscall` fillers for gaps, rejects unsorted or duplicate numbers, normalizes `compat` set to `-`, validates an optional `noreturn` column, and writes macro rows to the output.

## Dependencies
It depends on POSIX shell and `grep -E`. Consumers must define the emitted `__SYSCALL*` macros.

## Integration Points
Architecture entry code includes the generated table to build syscall dispatch definitions.

## Risks
Only decimal syscall numbers are matched. Bad `noreturn` strings are fatal. Missing native entry names intentionally fall back to `sys_ni_syscall`.

## Test/Build Signals
Success is a generated table with gap fillers and appropriate compat/noreturn macros. Duplicate or out-of-order table rows print an error and exit nonzero.
