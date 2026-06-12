# Research: sources/linux/tools/objtool/objtool.c

## Purpose
Provides objtool's main program entry, single-file open helper, paravirt target tracking helper, top-level path discovery, and global debug state.

## Important APIs/Data Structures
- Global `debug` and `indent` support `warn.h` debug macros.
- Static `struct objtool_file file` is the only active object state.
- `objtool_open_read()` opens an ELF read/write and initializes instruction/call lists and flags.
- `objtool_pv_add()` records paravirt replacement targets for noinstr validation.
- `top_level_dir()` derives a kernel-tree-relative path from `/proc/self/exe`.
- `main()` initializes signal handling, libsubcmd, pager, KLP dispatch, and generic `objtool_run()`.

## Control Flow
Startup installs signal handlers, initializes command helpers, dispatches `objtool klp ...` specially through `cmd_klp()`, otherwise passes arguments to `objtool_run()`. Object open initializes all list heads and mode flags before analysis.

## Dependencies
Uses libsubcmd, pager helpers, Linux kernel utility macros, objtool builtin/ELF/warn APIs, and `/proc/self/exe`.

## Integration Points
All objtool commands pass through this file. `objtool_open_read()` is the shared entry for check/ORC workflows; KLP subcommands use the main dispatcher but often open ELF files directly.

## Risks
The static file object prevents multiple simultaneous open objects in generic objtool flow. `top_level_dir()` assumes executable location relative to the kernel tree. Paravirt handling requires `pv_ops` to be initialized by architecture/checker code.

## Test/Build Signals
Signals include successful `objtool` command dispatch, clean failure on multiple opens, KLP subcommand routing, and crash/stack-overflow diagnostics from initialized signal handlers.
