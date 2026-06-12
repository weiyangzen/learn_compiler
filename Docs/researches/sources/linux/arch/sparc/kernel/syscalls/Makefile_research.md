# Research: sources/linux/arch/sparc/kernel/syscalls/Makefile

## Purpose
This makefile generates SPARC syscall-number headers and syscall-table include files from the architecture’s `syscall.tbl`. It is build-system glue that keeps userspace-visible `unistd_*.h` files and kernel-internal syscall table headers synchronized.

## Important APIs/data structures
- Derived directories: `arch/$(SRCARCH)/include/generated/uapi/asm` and `.../generated/asm`.
- Inputs: `$(src)/syscall.tbl`, scripts `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- Generated outputs:
  - UAPI: `unistd_32.h`, `unistd_64.h`
  - KAPI: `syscall_table_32.h`, `syscall_table_64.h`
- Rules/macros: `quiet_cmd_syshdr`, `cmd_syshdr`, `quiet_cmd_systbl`, `cmd_systbl`, `uapisyshdr-y`, `kapisyshdr-y`, `targets`.

## Control flow
- The makefile ensures the generated include directories exist via `$(shell mkdir -p ...)`.
- Pattern rules invoke `syscallhdr.sh` for exported syscall-number headers and `syscalltbl.sh` for kernel syscall table bodies.
- Target lists are expanded into the `targets` variable for Kbuild bookkeeping.
- `all` depends on all generated headers and performs no additional action.

## Dependencies
- Kbuild environment variables such as `SRCARCH`, `srctree`, `CONFIG_SHELL`, and `FORCE`.
- The syscall generation scripts and `syscall.tbl`.

## Integration points
- The generated `syscall_table_*.h` files are included by `systbls_32.S` and `systbls_64.S`.
- The generated `unistd_*.h` files become part of the exported userspace ABI headers for SPARC.

## Risks
- Build-time only, but stale or incorrect `syscall.tbl` data propagates into both kernel dispatch tables and userspace constants.
- The unconditional `mkdir -p` shell side effect is simple but assumes a normal writable generated-header tree during build.

## Test/build signals
- Successful generation of the four headers is the primary build signal.
- Incremental rebuild behavior depends on Kbuild’s `if_changed` machinery; syscall-table changes should regenerate the right outputs.
