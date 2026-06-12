# Research: sources/linux/arch/alpha/kernel/syscalls/Makefile

## Purpose
Defines the Alpha-specific syscall-table code generation step. It creates generated UAPI and kernel headers from `syscall.tbl` so assembly and C sources can consume synchronized syscall numbers and table entries.

## Important APIs/Data Structures
- Variables: `kapi`, `uapi`, `syscall`, `syshdr`, `systbl`.
- Targets: `$(uapi)/unistd_32.h`, `$(kapi)/syscall_table.h`, and `all`.
- Helper commands: `cmd_syshdr` invokes `scripts/syscallhdr.sh --emit-nr`; `cmd_systbl` invokes `scripts/syscalltbl.sh`.

## Control Flow
The Makefile eagerly creates the generated include directories, then declares two generated-header targets keyed from `syscall.tbl`. Building `all` forces both generated outputs. `uapisyshdr-y`, `kapisyshdr-y`, and `targets` register the outputs with Kbuild so dependency tracking and cleanup work correctly.

## Dependencies
- Kbuild variables such as `SRCARCH`, `src`, `srctree`, `CONFIG_SHELL`, and `if_changed`.
- Generator scripts under `scripts/`.
- Source manifest `arch/alpha/kernel/syscall.tbl`.

## Integration Points
- `systbls.S` includes the generated `asm/syscall_table.h`.
- User-visible Alpha syscall numbers come from the generated `include/generated/uapi/asm/unistd_32.h`.
- Kbuild drives this file as part of the Alpha arch build.

## Risks
- If the generated headers go stale or the generator scripts change format, syscall tables and numbers can diverge between C and assembly consumers.
- The file assumes directory creation via `$(shell mkdir -p ...)`; unusual build sandboxes could treat that differently from normal Kbuild recipes.

## Test/Build Signals
- Build success is generation of `arch/.../include/generated/.../unistd_32.h` and `syscall_table.h`.
- Rebuilding after editing `syscall.tbl` should refresh both outputs.
- Failures usually surface as missing generated headers or syscall table mismatches at compile time.
