# Research: sources/linux/drivers/net/ethernet/microchip/fdma/Kconfig

## Purpose

This Kconfig fragment declares the `FDMA` symbol for the Microchip Frame DMA helper API. It allows the shared FDMA support code to be built, primarily for Microchip switchcore users and compile-test coverage.

## Important APIs/Data Structures

- `config FDMA` is a boolean symbol.
- The prompt is visible only under `COMPILE_TEST`: `bool "FDMA API" if COMPILE_TEST`.
- The help text describes a common set of functions and data structures for interacting with Frame DMA engines across multiple Microchip switchcores.

## Control Flow

Kconfig evaluation decides whether `CONFIG_FDMA` is enabled. If enabled, the adjacent Makefile builds the FDMA object. There is no runtime control flow in this file.

## Dependencies

The only explicit Kconfig condition is `COMPILE_TEST` for prompt visibility. The symbol itself has no `depends on` or `select` lines in this file, so users may also be selected by other Kconfig entries outside this subset.

## Integration Points

- `CONFIG_FDMA` is consumed by `fdma/Makefile`.
- Drivers that use the shared FDMA API are expected to depend on or select this symbol elsewhere.
- The build product provides the exported symbols from `fdma_api.c`.

## Risks

- With no direct dependency constraints here, incorrect external selects could build FDMA in an environment missing implied DMA or networking support.
- Because the prompt is compile-test gated, normal product configuration likely relies on other symbols selecting `FDMA`; missing selects would produce unresolved references in dependent drivers.

## Test/Build Signals

Build signals are `CONFIG_FDMA=y` causing `fdma.o` to be included and `fdma_api.o` to compile. Negative coverage includes all dependent drivers building without unresolved FDMA symbols when `CONFIG_FDMA` is disabled.
