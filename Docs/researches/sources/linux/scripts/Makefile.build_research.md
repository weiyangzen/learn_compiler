# Research: sources/linux/scripts/Makefile.build

## Purpose
`Makefile.build` is the core recursive Kbuild engine for a directory. It reads that directory's Kbuild/Makefile, expands object/module/library/user/host target lists, builds objects, archives, module-order files, generated sources, and recurses into subdirectories.

## Important APIs/data structures
Key variables include `obj-y`, `obj-m`, `lib-y`, `always-y`, `targets`, `subdir-*`, `multi-obj-*`, `real-obj-*`, `targets-for-builtin`, and `targets-for-modules`. It includes `Kbuild.include`, `Makefile.compiler`, the local `kbuild-file`, `Makefile.lib`, and conditionally `Makefile.host`, `Makefile.userprogs`, and `Makefile.dtbs`.

## Control flow
The file initializes Kbuild variables, reads configuration and local build declarations, normalizes subdirectory and composite-object targets, then defines pattern rules for C, Rust, assembler, linker scripts, ASN.1 files, archives, module lists, and recursive descent. At the end it includes saved `.cmd` files and ensures target directories exist.

## Dependencies
It depends on compiler/linker tools, `fixdep`, `genksyms`/`gendwarfksyms`, `recordmcount`, `objtool`, `asn1_compiler`, optional Rust tooling, and included Kbuild fragments.

## Integration points
This makefile is invoked via `$(MAKE) -f scripts/Makefile.build obj=<dir>` from top-level and recursive builds. It is the bridge between local Kbuild declarations and actual compile/link commands.

## Risks
Composite-object expansion, module ordering, and delayed objtool/LTO paths are subtle. Missing FORCE prerequisites or mismatched `targets` entries can cause stale incremental builds or unexplained rebuilds.

## Test/build signals
Signals include correct `built-in.a`, `lib.a`, `modules.order`, `.mod`, object, generated, host, and user targets, plus accurate incremental behavior based on `.cmd` files.
