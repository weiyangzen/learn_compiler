# Research: sources/linux/arch/microblaze/kernel/syscalls/Makefile

## Purpose
Generates MicroBlaze syscall-number and syscall-table headers from `syscall.tbl`.

## Important APIs/Data Structures
Defines generated targets `unistd_32.h` under generated UAPI asm headers and `syscall_table.h` under generated kernel asm headers. Uses the helper scripts `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.

## Control Flow
Kbuild first ensures the generated include directories exist, then defines `SYSHDR` and `SYSTBL` commands. Building `all` regenerates the user-visible syscall number header and the kernel-internal syscall table header from `syscall.tbl`.

## Dependencies
Depends on Kbuild path variables, the shell scripts under `scripts/`, and the source `syscall.tbl`.

## Integration Points
`syscall_table.S` includes the generated kernel header, while UAPI consumers include the generated `unistd_32.h`.

## Risks
Stale generation would desynchronize syscall numbers, the assembly dispatch table, and user-visible constants.

## Test/Build Signals
Build signals are the `SYSHDR` and `SYSTBL` generated targets and the `all` phony target.
