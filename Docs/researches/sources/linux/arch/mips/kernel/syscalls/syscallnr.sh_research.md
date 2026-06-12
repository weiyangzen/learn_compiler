# Research: sources/linux/arch/mips/kernel/syscalls/syscallnr.sh

## Purpose
- Generates a minimal header that records the count of Linux syscalls for one MIPS ABI.
- Filters a syscall table by ABI and emits `__NR_<prefix>_Linux_syscalls`.

## Important APIs/Data Structures
- Inputs are `in`, `out`, ABI selector string, and macro `prefix`.
- `fileguard` is synthesized from the output filename to prevent multiple inclusion.
- The script uses `grep`, `sort -n`, and a shell `while read` loop to find the final syscall number and derive the count as `last_nr + 1`.

## Control Flow
- Converts the comma-separated ABI list into an extended-regex alternation.
- Filters matching table rows, sorts them numerically, iterates to the final entry, and writes a small guarded header containing only the syscall-count macro.

## Dependencies
- Depends on standard POSIX shell utilities and the syscall table format expected by the MIPS syscall build rules.

## Integration Points
- Called from the sibling `Makefile` to build `arch/.../generated/asm/unistd_nr_*.h`.
- Its output is consumed by kernel code that needs ABI-specific syscall count constants.

## Risks
- Assumes the syscall table is dense enough that `last_nr + 1` reflects count semantics expected by callers.
- The simple text pipeline is format-sensitive; extra whitespace or table-layout changes could break filtering silently.

## Test/Build Signals
- Primary validation is successful generation of guarded headers with the expected `__NR_*_Linux_syscalls` definition.
- Since it writes only one macro, diffing generated headers is the clearest build signal.
