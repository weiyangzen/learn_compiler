# Research: sources/linux/scripts/dummy-tools/ld

## Purpose
This script is a dummy linker for configuration probing. It generally succeeds without doing work and prints a GNU binutils-like version line when asked.

## Important APIs/data structures
- `arg_contain()` searches the argument list.
- `--version` or `-v` prints `GNU ld (scripts/dummy-tools/ld) 2.50` using the script basename.

## Control flow
The script defines the argument helper, checks for version flags, prints a version when present, and otherwise exits successfully by reaching the end of the shell script.

## Dependencies
It depends on `/bin/sh` and `basename`. Its behavior is intentionally parallel to the dummy `nm` and `objcopy` scripts.

## Integration points
When the dummy toolchain prefix is used, Kbuild/Kconfig linker probes can call this script as `ld` and receive successful capability checks or a plausible GNU version.

## Risks
It performs no linking and creates no output files. Any build stage that expects real linker side effects will fail later or silently miss artifacts.

## Test/build signals
The expected signal is successful tool version probing, especially commands containing `--version` or `-v`, during configuration generation.
