# Research: sources/linux/arch/s390/kernel/syscalls/Makefile

## Purpose
- Generates s390 syscall-number headers and the kernel syscall dispatch table from `syscall.tbl` during Kbuild.

## Important APIs and Data Structures
- `$(uapi)/unistd_%.h`: generated UAPI syscall-number headers emitted through `scripts/syscallhdr.sh`.
- `$(kapi)/syscall_table.h`: generated kernel dispatch initializer emitted through `scripts/syscalltbl.sh`.
- Variables `uapi`, `kapi`, `uapisyshdr-y`, and `kapisyshdr-y` define where generated products land under `arch/$(SRCARCH)/include/generated`.

## Control Flow
- The Makefile ensures the generated include directories exist with `mkdir -p`.
- `syscall.tbl` is passed to `syscallhdr.sh --emit-nr --abis common,$*` to produce `unistd_64.h`.
- The same table is passed to `syscalltbl.sh --abis common,$*` to produce `syscall_table.h`.
- `all` depends on the generated headers, and `targets` records the generated files for Kbuild bookkeeping.

## Dependencies
- Kbuild infrastructure plus `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- The local `syscall.tbl` contents determine both userspace-visible syscall numbers and kernel dispatch indices.

## Integration Points
- `kernel/syscall.c` includes the generated `asm/syscall_table.h`.
- Userspace ABI headers for s390 consume the generated `arch/.../generated/uapi/asm/unistd_64.h`.

## Risks
- Divergence between `syscall.tbl` and generated headers changes ABI numbers or dispatch order.
- Generation failures can silently break both kernel compilation and exported userspace headers if not caught in build logs.

## Test/Build Signals
- Primary signals are successful regeneration of `unistd_64.h` and `syscall_table.h` during Kbuild and clean recompilation of syscall users.
- Any syscall-table mismatch surfaces as compile failures in `syscall.c` or runtime dispatch bugs.
