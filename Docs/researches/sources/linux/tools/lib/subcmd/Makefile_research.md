# Research: sources/linux/tools/lib/subcmd/Makefile

## Purpose
Builds and installs the static `libsubcmd.a` library and its public headers for Linux tools.

## Important APIs/Data Structures
Defines `LIBFILE`, `SUBCMD_IN`, compiler/linker tools, `CFLAGS`, install paths, header list `HDRS`, and targets `all`, `install_lib`, `install_headers`, `install`, and `clean`.

## Control Flow
Derives `srctree` when unset, includes shared tools make fragments, configures warning/optimization flags, builds `libsubcmd-in.o` through `tools/build`, archives it into `libsubcmd.a`, and installs the library plus headers under `$(prefix)`.

## Dependencies
Includes `../../scripts/Makefile.include`, `../../scripts/utilities.mak`, and `$(srctree)/tools/build/Makefile.include`. Uses `CC`, `AR`, `RM`, `install`, and generated fixdep support.

## Integration Points
Other tools libraries/programs link against `libsubcmd.a` and include headers from `include/subcmd`.

## Risks
`WERROR` defaults to treating warnings as errors unless explicitly disabled. Install path quoting is hand-managed and depends on `DESTDIR`/`prefix` values. Clean uses `find ... | xargs $(RM)`, which can behave poorly with unusual paths.

## Test/Build Signals
`make -C tools/lib/subcmd` should produce `libsubcmd.a`; `make install_headers` should install `exec-cmd.h`, `help.h`, `pager.h`, `parse-options.h`, and `run-command.h`.
