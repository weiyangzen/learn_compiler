# Research: sources/linux/drivers/clk/socfpga/Kconfig

## Purpose
This Kconfig file defines the build switches for Intel/Altera SoCFPGA clock drivers, separating 32-bit Arria/Cyclone support from 64-bit Stratix/Agilex/N5X/Agilex5 support.

## Important APIs/Data Structures
- `config CLK_INTEL_SOCFPGA` is the common top-level option for SoCFPGA/eASIC clock support.
- `config CLK_INTEL_SOCFPGA32` controls legacy 32-bit controller sources.
- `config CLK_INTEL_SOCFPGA64` controls newer 64-bit clock-manager drivers.

## Control Flow
No runtime flow exists here. The file selects which source sets the directory Makefile builds based on architecture and `COMPILE_TEST`.

## Dependencies
- Architecture gating uses `ARCH_INTEL_SOCFPGA` plus `ARM` or `ARM64`.
- The split corresponds directly to the object groupings in `drivers/clk/socfpga/Makefile`.

## Integration Points
- Build-time bridge between SoCFPGA architecture support and the 32-bit versus 64-bit implementation files.
- Encodes product-family scoping for the various clock-manager driver generations.

## Risks
- The help text spans Intel and eASIC branding, so maintainers must keep the option names aligned with actual supported hardware families.
- Incorrect symbol selection can omit required clock-manager code for a given kernel target.

## Test/Build Signals
- `COMPILE_TEST` support allows both branches to receive broader build coverage.
- Presence or absence of the corresponding objects in the build is the main signal from this file.
