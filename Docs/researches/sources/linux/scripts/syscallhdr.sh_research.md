# Research: sources/linux/scripts/syscallhdr.sh

## Purpose
`syscallhdr.sh` generates a UAPI syscall number header from an architecture syscall table.

## Important APIs/Data Structures
Options are `--abis`, `--emit-nr`, `--offset`, and `--prefix`. Input rows are documented as `NR ABI NAME [NATIVE] [COMPAT]`. The generated include guard is derived from the output filename.

## Control Flow
The script parses options, validates `INFILE OUTFILE`, filters rows by ABI regex, writes guard boilerplate, emits `#define __NR_${prefix}${name} ${nr}` for each row, optionally applies an offset expression, optionally emits `__NR_${prefix}syscalls` under `__KERNEL__`, and writes the result atomically through shell redirection to the target file.

## Dependencies
It depends on POSIX shell, `grep -E`, `sed`, `basename`, and arithmetic expansion for the maximum syscall number.

## Integration Points
Architecture syscall table builds use it to generate user-visible syscall number headers.

## Risks
The ABI filter is interpolated into a regex, so option values must be controlled. Hex syscall numbers are accepted in filtering but arithmetic for `__NR_syscalls` may be shell-dependent if max is hex-like.

## Test/Build Signals
Success creates a guarded header with expected `__NR_` macros. Unrecognized options or wrong argument count print usage and exit nonzero.
