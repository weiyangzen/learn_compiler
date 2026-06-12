# Research: sources/linux/arch/m68k/kernel/syscalls/Makefile

## Purpose
This Makefile generates the architecture-specific syscall-number header and syscall-table header used by the m68k build.

## Important APIs/data structures
The main build products are `arch/$(SRCARCH)/include/generated/uapi/asm/unistd_32.h` and `arch/$(SRCARCH)/include/generated/asm/syscall_table.h`. It drives `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh` from the source `syscall.tbl`.

## Control flow
During the build, the `all` target ensures generated include directories exist, then runs the shell scripts through `if_changed` rules to emit the UAPI syscall-number header and the internal syscall-table header. The generated files are added to `targets` so kbuild tracks them.

## Dependencies
It depends on kbuild variables, `syscall.tbl`, and the common helper scripts under `scripts/`.

## Integration points
`syscalltable.S` includes the generated `asm/syscall_table.h`. Userspace-facing syscall numbers come from the generated `uapi/asm/unistd_32.h`.

## Risks
If the generator scripts or `syscall.tbl` format change, this arch Makefile must remain compatible. Because the generated headers are included by assembly and C, stale or mismatched outputs would break both build and ABI.

## Test/build signals
The direct signal is successful generation of both headers during a clean build. ABI-level validation comes from syscall numbering matching userspace expectations.
