# Research: sources/linux/arch/arm64/boot/dts/realtek/Makefile

## Purpose
This Makefile enumerates Realtek arm64 DTB outputs for multiple RTD SoC families and board products.

## Important APIs/data structures
The file is a flat sequence of `dtb-$(CONFIG_ARCH_REALTEK) += <board>.dtb` assignments. That makes it a pure manifest from the Realtek architecture config symbol to the final DTB artifact set.

## Control flow
Kbuild includes the listed boards whenever `CONFIG_ARCH_REALTEK` is enabled and then builds the corresponding DTBs with `dtc`.

## Dependencies
It depends on the Realtek DTS source files, the arm64 DTS build system, and the single architecture config guard used for all listed boards.

## Integration points
The file integrates the Realtek DTS subtree into `make dtbs` and any release packaging that publishes per-board DTBs.

## Risks
A single architecture guard covering many SoC generations means filename drift is the dominant risk. Any DTS rename, board deprecation, or new variant addition must be mirrored here or the expected output set becomes inconsistent.

## Test/build signals
The build signal is straightforward: the listed DTBs should appear when `CONFIG_ARCH_REALTEK=y`. Missing artifacts or missing-rule failures usually indicate a mismatch between this manifest and the DTS filenames.
