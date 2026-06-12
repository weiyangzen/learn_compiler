# Research: sources/linux/drivers/clk/sifive/Makefile

## Purpose
This Makefile connects the SiFive PRCI driver object to the `CONFIG_CLK_SIFIVE_PRCI` Kconfig symbol.

## Important APIs/Data Structures
- `obj-$(CONFIG_CLK_SIFIVE_PRCI) += sifive-prci.o` is the only rule in the file.

## Control Flow
There is no runtime control flow. At build time, enabling `CONFIG_CLK_SIFIVE_PRCI` causes the PRCI implementation to be compiled and linked into the kernel or module.

## Dependencies
- Depends entirely on the Kconfig symbol defined in `drivers/clk/sifive/Kconfig`.

## Integration Points
- Acts as the build-system bridge between the SiFive Kconfig menu and `sifive-prci.c`.

## Risks
- Minimal file, but any future split of the PRCI implementation into multiple translation units must update this rule.

## Test/Build Signals
- The build either includes or excludes `sifive-prci.o`; there are no other signals in this file.
