# Research: sources/linux/scripts/dummy-tools/nm

## Purpose
This script is a dummy `nm` utility for Kconfig and build-environment probes. It exists to satisfy command availability and version checks without requiring a real target binutils package.

## Important APIs/data structures
- `arg_contain()` searches arguments.
- `--version` or `-v` prints a GNU-style `nm` version string derived from `basename $0`.

## Control flow
The script checks only for version flags. If present it prints the version and exits; otherwise it exits successfully with no output.

## Dependencies
It depends on `/bin/sh` and `basename`.

## Integration points
It is part of the `scripts/dummy-tools/` prefix used with `CROSS_COMPILE` for broad Kconfig generation. Any script that only checks `nm` exit status or version can be satisfied by it.

## Risks
It cannot inspect object symbols. Using it in a real build or post-link analysis path would hide missing symbol information and produce empty output.

## Test/build signals
Signals are successful `nm --version`/`nm -v` probes and no accidental use in a real object-processing stage.
