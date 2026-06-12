# Research: sources/linux/arch/mips/kernel/syscalls/Makefile

## Purpose
- Generates MIPS syscall-number and syscall-table headers from per-ABI syscall table files.
- Bridges Kbuild rules to the generic syscall header/table generation scripts plus the local `syscallnr.sh`.

## Important APIs/Data Structures
- `kapi` and `uapi` point at generated kernel-internal and userspace header directories.
- `quiet_cmd_syshdr`, `quiet_cmd_sysnr`, and `quiet_cmd_systbl` define the three generation commands.
- Pattern rules build `unistd_%.h`, `unistd_nr_%.h`, and `syscall_table_%.h`.
- Prefix variables `sysnr_pfx_unistd_nr_*` define ABI-specific macro prefixes (`N32`, `64`, `O32`).

## Control Flow
- The makefile ensures the generated include directories exist, then wires pattern rules from `syscall_%.tbl` inputs to generated headers.
- `all` depends on all UAPI syscall headers and kernel internal syscall number/table headers for n32, n64, and o32.

## Dependencies
- Depends on `scripts/syscallhdr.sh`, `scripts/syscalltbl.sh`, and the local `syscallnr.sh`.
- Consumes `syscall_*.tbl` inputs, though those table files are outside this work item.

## Integration Points
- Feeds generated headers into both the MIPS kernel build and exported UAPI headers.
- Defines the path by which architecture syscall metadata reaches syscall dispatch code and userspace constants.

## Risks
- The rules assume supporting scripts and table files stay format-compatible; changes there can silently skew generated headers.
- ABI prefix mismatch would generate wrong `__NR_*_Linux_syscalls` macro names for consumers.

## Test/Build Signals
- This file is itself a build-system signal: successful `make` generation of the six target headers is its primary validation.
- `targets += ...` and `PHONY += all` show it is expected to run during normal Kbuild header generation.
