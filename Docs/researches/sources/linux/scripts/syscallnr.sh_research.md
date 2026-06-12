# Research: sources/linux/scripts/syscallnr.sh

## Purpose
`syscallnr.sh` generates a private header containing only the total number of syscalls for selected ABIs.

## Important APIs/Data Structures
Options are `--abis` and `--prefix`. It reads the same table format as the other syscall scripts and derives `_ASM_<OUTFILE>` include guards.

## Control Flow
The script filters rows matching syscall-number and ABI patterns, sorts them numerically, tracks the last syscall number in `max`, then emits `#define __NR_${prefix}syscalls $(($max + 1))` inside the guard.

## Dependencies
It depends on POSIX shell, `grep -E`, `sort -n`, `sed`, and `basename`.

## Integration Points
Architecture builds use the generated header where only syscall count is needed, rather than the full UAPI number list.

## Risks
It does not check for gaps, duplicates, or sort errors beyond using the last sorted number. ABI regex interpolation has the same controlled-input assumption as related scripts.

## Test/Build Signals
Success creates a small guarded header with one `__NR_*syscalls` macro. Empty matches result in a count based on the initial `max=0`, which should be reviewed for unexpected ABI filters.
