# Research: sources/linux/drivers/pcmcia/sa1100_generic.h

## Purpose
Declares legacy SA1100 machine-specific PCMCIA initialization entry points and includes the shared SoC and SA11xx base interfaces.

## Important APIs/data structures
The header lists `pcmcia_*_init(struct device *)` prototypes for many SA1100 boards and includes `soc_common.h` plus `sa11xx_base.h`.

## Control flow
No executable code is present. The generic SA1100 driver compiles a table of available legacy init functions based on configuration and calls them at runtime.

## Dependencies
Depends on `struct device` declarations and the included SA11xx/SoC PCMCIA headers. Actual definitions are conditional on board-specific source files and Kconfig.

## Integration points
Used by legacy board implementations such as `sa1100_h3600.c` and by `sa1100_generic.c` to discover machine-specific setup.

## Risks
The header declares more board initializers than may be built in a given configuration; callers must guard entries with the proper `CONFIG_*` symbols to avoid link failures.

## Test/build signals
Compile/link success with selected board configs validates that declared init functions are defined. Runtime validation occurs when the legacy platform probe finds a matching machine and returns success.
