# Research: sources/linux/drivers/clk/starfive/Makefile

## Purpose
This Makefile maps StarFive clock Kconfig symbols to their implementation objects.

## Important APIs/Data Structures
It uses standard kbuild `obj-$(CONFIG_...) += file.o` rules. The shared helper is `clk-starfive-jh71x0.o`; SoC and domain drivers are added conditionally for JH7100 and JH7110 variants.

## Control Flow
There is no runtime flow. At build time, each enabled Kconfig symbol contributes its object file to the kernel or module build.

## Dependencies
The file depends on the Kconfig symbols defined in the sibling `Kconfig` and on the named source files existing with matching symbol expectations.

## Integration Points
This is the build-time connection between StarFive configuration and actual driver linkage. It is also where the shared helper layer is separated from SoC-specific frontends.

## Risks
Any mismatch between Kconfig and object list causes either unused code or missing drivers. Because some domain drivers are modules while others are built-in, changing one line can also alter init ordering and provider availability.

## Test/Build Signals
The primary signals are successful kbuild resolution for each enabled symbol and correct built-in versus module placement for the associated driver source.
