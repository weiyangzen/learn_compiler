# Research: sources/linux/scripts/Makefile.modfinal

## Purpose
`Makefile.modfinal` performs the final link of loadable kernel modules from preliminary module objects and generated module metadata.

## Important APIs/data structures
It reads `modules.order`, builds `%.mod.o`, `.module-common.o`, and `%.ko`, defines `cmd_ld_ko_o`, optional `cmd_btf_ko`, `cmd_check_tracepoint`, and custom `if_changed_except` logic.

## Control flow
The file includes config and build helpers, derives module names from `modules.order`, compiles generated `.mod.c` files and common module code, links each `.ko` with `module.lds`, optionally regenerates module BTF based on `.ko` or `vmlinux` changes, and optionally checks unused tracepoints.

## Dependencies
It depends on `scripts/module.lds`, generated `.mod.c` files from modpost, `.module-common.c`, linker, optional `vmlinux` for BTF base, `gen-btf.sh`, and `tracepoint-update`.

## Integration points
It is the stage after `Makefile.modpost` and before module install. External and in-tree module builds both rely on the `.ko` outputs from this file.

## Risks
BTF generation is skipped when `vmlinux` is unavailable, which affects debug metadata. `if_changed_except` deliberately excludes `vmlinux` from relink decisions while still allowing BTF regeneration.

## Test/build signals
Module builds should produce `.ko` files, `.mod.o`, `.module-common.o`, optional BTF messages, and saved command files.
