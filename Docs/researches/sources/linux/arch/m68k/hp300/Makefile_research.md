# Research: sources/linux/arch/m68k/hp300/Makefile

## Purpose
Defines the set of object files built for the `arch/m68k/hp300` machine-specific directory.

## Important APIs/Data Structures
- `obj-y := config.o time.o reboot.o`.
- SPDX marker identifies the file as GPL-2.0-only licensed build metadata.

## Control Flow
- There is no executable control flow.
- Kbuild includes all three objects unconditionally when the `hp300` machine directory is selected.

## Dependencies
- Depends on Kbuild semantics for `obj-y`.
- Implicitly depends on the corresponding source files existing and assembling/compiling successfully.

## Integration Points
- Pulls HP300 platform initialization, timer handling, and reboot support into the m68k kernel image.
- Serves as the build-level integration node for the other `hp300` files in this work item.

## Risks
- Minimal logic here; the main risk is stale object lists when sources are renamed or split.
- Because everything is unconditional, a broken `reboot.S` or `time.c` blocks the whole platform build.

## Test/Build Signals
- The file itself is the primary build signal: successful `obj-y` resolution proves the platform wiring is intact.
- No tests are defined here.
