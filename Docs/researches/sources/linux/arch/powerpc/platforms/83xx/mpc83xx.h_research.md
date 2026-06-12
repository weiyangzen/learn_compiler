# Research: sources/linux/arch/powerpc/platforms/83xx/mpc83xx.h

## Purpose
This header defines 83xx USB/clock/pinmux register constants and declares the shared 83xx helper APIs used across board files.

## Important APIs/Data Structures
Important content includes offsets and masks for `SCCR`, `SICRL`, `SICRH`, USB control, and USB port status registers, plus declarations for `mpc83xx_restart()`, `mpc83xx_time_init()`, `mpc83xx_ipic_init_IRQ()`, the three USB config helpers, `mpc83xx_setup_pci()`, `mpc83xx_declare_of_platform_devices()`, and `mpc83xx_setup_arch()`.

## Control Flow
No executable control flow is present. Compile-time conditional declaration of `mpc83xx_setup_pci()` becomes a `NULL` macro when PCI is disabled.

## Dependencies
Depends on the implementations in `misc.c` and the USB helper source files.

## Integration Points
Included by all 83xx board files in this subset, giving them access to common register definitions and machine helper prototypes.

## Risks
These register constants are shared across several SoC families, so accidental misuse of the wrong mask/offset pair on a different chip family would break USB/pinmux setup.

## Test/Build Signals
Successful compilation of board files and USB helpers is the main signal. There is no direct runtime behavior.
