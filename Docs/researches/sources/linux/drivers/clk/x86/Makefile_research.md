# Research: sources/linux/drivers/clk/x86/Makefile

## Purpose
This Makefile maps x86 clock drivers to their platform symbols: AMD FCH, Intel LPSS/PMC Atom, and MaxLinear LGM CGU.

## Important APIs/Data Structures
- `obj-$(CONFIG_X86_AMD_PLATFORM_DEVICE) += clk-fch.o`
- `obj-$(CONFIG_X86_INTEL_LPSS) += clk-lpss-atom.o clk-pmc-atom.o`
- `obj-$(CONFIG_CLK_LGM_CGU) += clk-cgu.o clk-cgu-pll.o clk-lgm.o`

## Control Flow
- Kbuild conditionally includes each family of objects based on the corresponding global Kconfig selection.

## Dependencies
- Depends on platform-wide x86 config symbols rather than local symbols for AMD and Intel drivers.

## Integration Points
- `clk-lgm.o` depends on the helper layers in `clk-cgu.o` and `clk-cgu-pll.o`.
- `clk-pmc-atom.o` complements `clk-lpss-atom.o` under the same Intel LPSS config.

## Risks
- The mixed ownership of config symbols can make it easy to miss which driver family is actually built for a given kernel config.

## Test/Build Signals
- Build coverage across multiple x86 platform configs is the main signal.
- No tests are defined here.
