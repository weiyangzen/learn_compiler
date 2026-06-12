# Research: sources/linux/drivers/net/ethernet/microchip/fdma/Makefile

## Purpose

This Makefile wires the Microchip FDMA helper API into the kernel build when `CONFIG_FDMA` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_FDMA) += fdma.o` creates the composite object target for the FDMA API.
- `fdma-y += fdma_api.o` adds the implementation file to that composite target.

## Control Flow

The kernel build system evaluates `CONFIG_FDMA`. If it is enabled, `fdma.o` is linked from `fdma_api.o`; otherwise no object from this directory is built.

## Dependencies

This file depends on the kernel kbuild composite-object conventions and the Kconfig symbol from `fdma/Kconfig`.

## Integration Points

- The build result supplies exported FDMA helper symbols to Microchip switchcore drivers.
- Source-level implementation is in `fdma_api.c`, with public definitions in `fdma_api.h`.

## Risks

- Adding more FDMA implementation files requires extending `fdma-y`; otherwise code may compile in isolation but never link into the composite object.
- If external Kconfig users select `FDMA`, this Makefile is the only path that ensures the exported helper implementation is present.

## Test/Build Signals

The key build signal is that `make` with `CONFIG_FDMA=y` compiles `fdma_api.o` and links it into `fdma.o`. With `CONFIG_FDMA=n`, no FDMA object should appear from this directory.
