# Research: sources/linux/scripts/Makefile.modpost

## Purpose
`Makefile.modpost` runs `scripts/mod/modpost` to generate module metadata C files and symbol version dumps.

## Important APIs/data structures
It defines `MODPOST`, `modpost-args`, `modpost-deps`, `output-symdump`, `.vmlinux.objs`, `missing-input`, and optional namespace, modversion, trimming, and warning flags.

## Control flow
The file assembles modpost flags from config and build mode, reads `modules.order` when modules are enabled, generates `.vmlinux.objs` from `vmlinux.a` and libraries for in-tree modversion work, selects `vmlinux.o` or missing-input behavior, includes external module Makefile data for `KBUILD_EXTRA_SYMBOLS`, then runs modpost to produce `Module.symvers`, `vmlinux.symvers`, or `modules-only.symvers`.

## Dependencies
It depends on `scripts/mod/modpost`, `modules.order`, `vmlinux.o` or external `Module.symvers`, archives, optional unused-symbol whitelist, and local module Kbuild files.

## Integration points
This stage bridges object compilation and final module linking by creating `<module>.mod.c` and exported symbol version data.

## Risks
Missing `vmlinux.o` or `Module.symvers` degrades dependency/modversion accuracy and can lead to unresolved symbol errors. Command-line length is avoided by passing `modules.order` with `-T`.

## Test/build signals
Modpost builds should emit `MODPOST`, produce the expected symvers file, generate `.mod.c` files, and warn when required symbol inputs are missing.
