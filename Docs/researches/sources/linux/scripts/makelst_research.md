# Research: sources/linux/scripts/makelst

## Purpose
`makelst` emits mixed source and assembly listing output for an object file, adjusting VMAs so relocations line up with `System.map`.

## Important APIs/Data Structures
The script API is positional: object file, `System.map`, and objdump executable. The helper `field()` extracts whitespace-separated fields from command output.

## Control Flow
It queries the first `.text` function symbol from objdump, looks up that function in `System.map`, computes an address delta, and runs objdump with `-r --source --adjust-vma=<delta>`.

## Dependencies
It depends on POSIX shell, `grep`, `printf`, a readable `System.map`, and an objdump implementation supporting `--syms`, `--source`, and `--adjust-vma`.

## Integration Points
Comments document Makefile usage for building `%.lst` from `%.c` after compiling with debug info.

## Risks
Symbol lookup uses simple grep and can match unexpected names. If `System.map` is missing, the script warns but still runs with zero adjustment.

## Test/Build Signals
Useful output is objdump source/assembly with addresses matching the final linked kernel. A `No System.map` message indicates degraded address fidelity.
