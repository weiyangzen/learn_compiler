# Research: sources/linux/drivers/clk/socfpga/Makefile

## Purpose
This Makefile maps the SoCFPGA Kconfig symbols to the correct set of 32-bit and 64-bit clock-driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_CLK_INTEL_SOCFPGA32)` pulls in the legacy `CLK_OF_DECLARE`-style files for PLL, gate, and peripheral clocks.
- `obj-$(CONFIG_CLK_INTEL_SOCFPGA64)` pulls in the newer Stratix/Agilex platform-driver stack and its shared helper files.

## Control Flow
There is no runtime control flow. Build-time symbol evaluation decides whether the legacy and/or modern driver families are compiled.

## Dependencies
- Directly depends on `CONFIG_CLK_INTEL_SOCFPGA32` and `CONFIG_CLK_INTEL_SOCFPGA64` from the directory Kconfig.

## Integration Points
- Documents the architectural split in the source tree: legacy SoCFPGA files versus Stratix/Agilex platform drivers.
- Ensures helper files such as `clk-pll-s10.o` only appear in the modern build.

## Risks
- Any source-file split or rename across the two driver generations requires synchronized updates here.
- Because both branches are additive, accidental symbol combinations can compile more code than expected under `COMPILE_TEST`.

## Test/Build Signals
- Build success for each Kconfig branch is the only signal provided by this file.
