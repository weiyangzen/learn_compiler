# Research: sources/linux/scripts/dummy-tools/gcc

## Purpose
This shell script is a fake GCC used for Kconfig probing when a real cross compiler is unavailable. It makes most compiler feature checks succeed so configuration menus expose a broad superset of options.

## Important APIs/data structures
- `arg_contain()` tests whether a requested argument is present.
- `--version` prints a GCC-like banner.
- `-E -` preprocesses probe input by substituting GCC version macros and long-double support.
- `-Wa,--version` prints a GNU assembler-like banner.
- `-S` handles stack protector, PowerPC mprofile, and patchable-function-entry probes.
- `-print-file-name=plugin` returns the in-tree dummy plugin directory.

## Control flow
The script checks arguments in a fixed order and exits early for recognized probes. Most unrecognized invocations fall through successfully. A special `-D__SIZEOF_INT128__=0` case exits with failure because the relevant kernel check expects an inverted result.

## Dependencies
It depends on `/bin/sh`, `sed`, `grep`, `dirname`, and `readlink`. It also depends on the dummy plugin directory and empty `plugin-version.h`.

## Integration points
It is intended for `make CROSS_COMPILE=scripts/dummy-tools/ oldconfig`. Kconfig and helper scripts call it as `$(CC)` to infer compiler, assembler, and plugin capabilities.

## Risks
It is not a compiler and should not be used for real object builds. Probe-specific output can become stale when kernel helper scripts change their expected command lines.

## Test/build signals
Signals include successful `oldconfig` with `CROSS_COMPILE=scripts/dummy-tools/`, `--version` setting GCC identity checks, `-print-file-name=plugin` satisfying GCC plugin checks, and selected architecture probe scripts seeing expected assembly text.
