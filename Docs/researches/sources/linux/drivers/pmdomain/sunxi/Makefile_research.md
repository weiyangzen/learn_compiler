# Research: sources/linux/drivers/pmdomain/sunxi/Makefile

## Purpose
This Makefile maps Sunxi PM domain Kconfig symbols to the power-domain driver objects built for this platform directory.

## Important APIs/Data Structures
There are no runtime APIs. The important data is the `obj-$(CONFIG_...) += ...` mapping: CONFIG_SUN20I_PPU -> sun20i-ppu.o; CONFIG_SUN50I_H6_PRCM_PPU -> sun50i-h6-prcm-ppu.o; CONFIG_SUN55I_PCK600 -> sun55i-pck600.o. These object names must match source files and Kconfig symbols exactly.

## Control Flow
During a kernel build, kbuild evaluates each `obj-*` assignment after configuration. Enabled symbols append their objects to the directory build list; disabled symbols drop them entirely.

## Dependencies
This file depends on the sibling Kconfig fragment for symbol definitions and on kbuild for object expansion. The C drivers provide their own runtime dependencies through headers, initcall registration, and device-tree match tables.

## Integration Points
The Makefile is the bridge between configuration and compiled platform PM-domain providers. It also determines whether shared family drivers and SoC-specific table objects are linked together.

## Risks
A typo in either the symbol or object filename silently removes support for an SoC from many configurations. Shared-driver objects must be built when any table object references their exported match data or init path.

## Test/Build Signals
Run a targeted `make M=drivers/pmdomain/<platform>` inside a configured kernel tree, plus `COMPILE_TEST=y` builds for the listed symbols. Missing objects, undefined references, or unused config entries indicate broken build wiring.
