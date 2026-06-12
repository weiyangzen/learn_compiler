# Research: sources/linux/drivers/clk/mstar/Makefile

## Purpose
- Wires the MStar clock-driver object files to their Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_MSTAR_MSC313_CPUPLL) += clk-msc313-cpupll.o`
- `obj-$(CONFIG_MSTAR_MSC313_MPLL) += clk-msc313-mpll.o`

## Control Flow
- Build-time only: when the matching Kconfig symbol is enabled, kbuild compiles and links the corresponding object.

## Dependencies
- Depends on the symbols declared in `sources/linux/drivers/clk/mstar/Kconfig`.

## Integration Points
- Connects the MStar subtree to the Linux kbuild system.

## Risks
- None in isolation; this file is a straightforward mapping layer.

## Test/Build Signals
- Build signal: the subtree has only two concrete driver objects, making build coverage easy to reason about.
