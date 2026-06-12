# Research: sources/linux/drivers/clk/x86/Kconfig

## Purpose
This Kconfig file enables the Lightning Mountain CGU clock driver for x86-based MaxLinear/Intel SoCs.

## Important APIs/Data Structures
- `config CLK_LGM_CGU` is a `bool` gated by OF, MMIO, and `X86 || COMPILE_TEST`, and selects `MFD_SYSCON` plus `OF_EARLY_FLATTREE`.

## Control Flow
- When enabled, the local Makefile links the CGU core, PLL support, and LGM SoC clock description.

## Dependencies
- Depends on OF-based device discovery and memory-mapped register access.

## Integration Points
- Only the LGM CGU driver is configured here; other x86 clock objects in the directory are controlled by unrelated global platform symbols.

## Risks
- Misconfiguration can build the generic x86 platform drivers but omit the OF-based LGM CGU support.

## Test/Build Signals
- `COMPILE_TEST` allows coverage outside real LGM hardware.
- No tests are defined here.
