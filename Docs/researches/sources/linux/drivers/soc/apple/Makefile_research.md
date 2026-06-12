# Research: sources/linux/drivers/soc/apple/Makefile

## Purpose
Maps Apple SoC Kconfig symbols to composite kbuild objects.

## Important APIs/data structures
Defines composite objects `apple-mailbox-y`, `apple-rtkit-y`, `apple-sart-y`, and `apple-tunable-y`, with `apple-rtkit.o` built from both `rtkit.o` and `rtkit-crashlog.o`.

## Control flow
kbuild descends into the file, selects the composite object matching enabled config symbols, and links each component object into its module or built-in object.

## Dependencies
Depends on the symbols from Apple Kconfig and the listed source files.

## Integration points
This file ensures RTKit crashlog parsing is linked with the RTKit protocol core and maps public Apple helper libraries into kernel builds.

## Risks
Missing a component in a composite object would create unresolved symbols or silently drop functionality. The RTKit split makes `rtkit-crashlog.o` easy to forget when refactoring.

## Test/build signals
Builds with `CONFIG_APPLE_MAILBOX`, `CONFIG_APPLE_RTKIT`, `CONFIG_APPLE_SART`, and `CONFIG_APPLE_TUNABLE` validate object wiring.
