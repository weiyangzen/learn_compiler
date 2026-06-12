# Research: sources/linux/scripts/livepatch/klp-build

## Purpose
`klp-build` builds a livepatch kernel module from one or more patch files by compiling original and patched kernels, diffing changed objects with `objtool klp`, and linking the resulting replacement objects into a `.ko`.

## Important APIs/Data Structures
The script exposes CLI options for output name, jobs, verbose mode, atomic replace, debug tracing, checksum reporting, preserved temporary directories, and short-circuit restart stages. Important state is held in Bash arrays such as `PATCHES`, `APPLIED_PATCHES`, and `STASHED_FILES`, plus directory variables under `klp-tmp` for original objects, patched objects, diffs, and module build output.

## Control Flow
Execution parses arguments, validates config and patches, snapshots the kernel version, builds the original tree, fixes and applies patches, builds the patched tree, copies changed objects, runs object diffs, optionally reports first changed instructions, and builds the final module. Traps revert patches and restore stashed files.

## Dependencies
It depends on Bash 4.4, Kbuild, `.config`, `patch`, `gawk`, `recountdiff`, `fix-patch-lines`, `tools/objtool/objtool`, `objcopy`, and normal kernel build tools.

## Integration Points
It must run from the kernel root and integrates with livepatch Kconfig (`CONFIG_LIVEPATCH`, `CONFIG_KLP_BUILD`), objtool KLP commands, `scripts/livepatch/init.c`, and external module Kbuild.

## Risks
Unsupported inputs include `lib/*` and assembly patches. Dirty-tree version handling is invasive because it temporarily edits `scripts/setlocalversion`. Failed cleanup can leave patches applied or stale `klp-tmp` state.

## Test/Build Signals
Useful signals are successful original/patched `make vmlinux modules`, a non-empty diff object set, `objtool klp post-link` success, and final `SUCCESS` with the requested `.ko`.
