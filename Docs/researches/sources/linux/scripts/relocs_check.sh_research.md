# Research: sources/linux/scripts/relocs_check.sh

## Purpose
`relocs_check.sh` lists dynamic relocations from `vmlinux` while filtering out relocations known to be legitimate because they target unresolved weak symbols.

## Important APIs/Data Structures
The script accepts `objdump`, `nm`, and `vmlinux` as positional arguments. Its only derived data set is `undef_weak_symbols`, extracted from `nm "$vmlinux"` with `awk '$1 ~ /w/ { print $2 }'`.

## Control Flow
It collects weak undefined symbols, runs `$objdump -R "$vmlinux"`, keeps lines containing relocation names via `grep -E '\<R_'`, and conditionally removes lines matching weak undefined symbols with `grep -F -w -v`.

## Dependencies
It depends on POSIX shell, `awk`, `grep`, `nm`, and `objdump`. The output format assumptions are the weak-symbol layout from `nm` and dynamic relocation layout from `objdump -R`.

## Integration Points
Architecture-specific relocation checks can call this script to receive suspicious relocations after common weak-symbol filtering.

## Risks
Malformed or localized tool output can break filtering. If a weak symbol name appears in a relocation line for another reason, the filter may suppress a useful diagnostic.

## Test/Build Signals
The signal is the filtered stdout list: empty output indicates no suspicious relocations after weak-symbol removal, while remaining relocation lines should be reviewed by the caller.
