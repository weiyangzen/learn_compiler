# Research: sources/linux/drivers/net/ethernet/cortina/Makefile

## Purpose
This Makefile connects the Cortina Gemini Ethernet Kconfig symbol to the driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_GEMINI_ETHERNET) += gemini.o` builds `gemini.c` when the driver is enabled.

## Control Flow
Kbuild expands the `obj-*` assignment based on whether `CONFIG_GEMINI_ETHERNET` is `y`, `m`, or unset, producing built-in, module, or no object respectively.

## Dependencies
Depends on Kbuild and the symbol defined in `cortina/Kconfig`.

## Integration Points
Integrates the Cortina Gemini driver into the kernel's Ethernet driver build.

## Risks
Any source split or object rename must update this file or the driver will silently stop building for the enabled config.

## Test/Build Signals
A kernel build with `CONFIG_GEMINI_ETHERNET=y` should include `gemini.o`; with `m`, it should produce the corresponding module object.
