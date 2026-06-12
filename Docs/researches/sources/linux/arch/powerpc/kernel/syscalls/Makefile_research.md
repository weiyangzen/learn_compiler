# Research: sources/linux/arch/powerpc/kernel/syscalls/Makefile

## Purpose
Generates PowerPC syscall ABI headers and syscall table headers from `syscall.tbl` during the kernel build.

## Important APIs/data structures
- Input:
  `$(src)/syscall.tbl`.
- Generator scripts:
  `scripts/syscallhdr.sh`, `scripts/syscalltbl.sh`.
- Outputs:
  `arch/.../include/generated/uapi/asm/unistd_32.h`,
  `unistd_64.h`,
  `arch/.../include/generated/asm/syscall_table_32.h`,
  `syscall_table_64.h`,
  `syscall_table_spu.h`.

## Control flow
- Ensures the generated include directories exist.
- Assigns ABI sets per output target, then runs either `syscallhdr.sh --emit-nr` or `syscalltbl.sh` with the selected ABI list.
- Exposes the generated headers through `uapisyshdr-y`, `kapisyshdr-y`, and `targets`, and defines `all` to build them.

## Dependencies
- Kernel build system helpers like `if_changed`.
- Shared syscall generator scripts from `scripts/`.
- The ABI partitioning encoded in `syscall.tbl`.

## Integration points
- The generated `syscall_table_*.h` headers are included by `systbl.c`.
- The generated `unistd_*.h` headers become exported UAPI syscall number headers for userspace and in-kernel consumers.

## Risks
- A stale or malformed `syscall.tbl` affects both runtime syscall dispatch and exported syscall numbers.
- ABI selection strings (`common,nospu,32`, etc.) are build-contract critical; changing them alters generated tables.

## Test/build signals
- Build signals:
  this file is itself a build rule; success is visible through generated headers and incremental rebuild behavior.
- Useful validation:
  clean generation of all listed headers, rebuild on `syscall.tbl` changes, and compile of `systbl.c` against generated outputs.
