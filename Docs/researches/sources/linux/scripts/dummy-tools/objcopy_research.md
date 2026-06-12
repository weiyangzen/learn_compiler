# Research: sources/linux/scripts/dummy-tools/objcopy

## Purpose
This script is a dummy `objcopy` for configuration-time probing. It reports a plausible GNU objcopy version but otherwise does no object transformation.

## Important APIs/data structures
- `arg_contain()` checks for a flag in the argument list.
- `--version` or `-v` prints a GNU-style version line using the script basename.

## Control flow
After defining `arg_contain()`, the script prints and exits for recognized version queries. All other invocations fall through to shell success with no output.

## Dependencies
It depends on `/bin/sh` and `basename`.

## Integration points
The script is used under the dummy cross-tool prefix so Kconfig or helper scripts can assume objcopy-like capabilities while creating portable configurations.

## Risks
It creates no copied or converted object files. Real build rules that require sections to be stripped, renamed, or converted must not use this dummy.

## Test/build signals
Expected signals are successful version/capability probes and absence from actual artifact-producing build logs.
