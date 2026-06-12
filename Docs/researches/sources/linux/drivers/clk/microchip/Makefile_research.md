# Research: sources/linux/drivers/clk/microchip/Makefile

## Purpose
This Makefile maps the Microchip clock Kconfig symbols onto the actual object files that implement each clock family. It is the build glue for PIC32 and PolarFire clock support.

## Important APIs/Data Structures
The important declarations are the `obj-$(CONFIG_...) += ...` lines: `clk-core.o` under `COMMON_CLK_PIC32`, `clk-pic32mzda.o` under `PIC32MZDA`, and both `clk-mpfs.o` plus `clk-mpfs-ccc.o` under `MCHP_CLK_MPFS`. There are no runtime data structures.

## Control Flow
Kbuild evaluates the configuration symbols and conditionally adds the corresponding objects to the kernel or module build. `clk-core.o` is the reusable PIC32 helper layer, while `clk-pic32mzda.o` is the SoC-specific assembly of that layer. The MPFS family is split across two providers, so one symbol enables both objects together.

## Dependencies
This file depends on symbols defined in the Microchip Kconfig file and, for `CONFIG_PIC32MZDA`, on the wider architecture configuration. It assumes the source filenames and exported symbols in the Microchip clock subtree remain stable.

## Integration Points
It integrates directly with Kbuild and indirectly with the source files it references. Any renaming, driver split, or new SoC support in the Microchip clock directory must be reflected here to become build-visible.

## Risks
The main risk is stale object lists. If a source file starts depending on another helper object that is not listed here, builds fail at link time. Conversely, enabling the wrong file for a symbol can expose unresolved references on unsupported configurations.

## Test/Build Signals
Build output is the entire validation mechanism: when the relevant configs are enabled, these objects should compile and link; when disabled, they should not appear in the build. `make V=1` or generated `.cmd` files are the usual ways to confirm the exact object inclusion path.
