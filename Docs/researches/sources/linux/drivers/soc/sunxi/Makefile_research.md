# Research: sources/linux/drivers/soc/sunxi/Makefile

## Purpose
This Makefile maps sunXi SoC Kconfig symbols to the corresponding driver objects.

## Important APIs/data structures
It contains two kbuild rules: `obj-$(CONFIG_SUNXI_MBUS) += sunxi_mbus.o` and `obj-$(CONFIG_SUNXI_SRAM) += sunxi_sram.o`.

## Control flow
Kbuild includes or omits each object based on the boolean Kconfig symbols. Since both symbols are bool, these are built-in objects when enabled rather than standalone modules.

## Dependencies
The file depends on `SUNXI_MBUS` and `SUNXI_SRAM` from the local Kconfig and on source files with matching object basenames.

## Integration points
It is included by the parent SoC drivers Makefile. The built-in nature matters because `sunxi_mbus` registers an `arch_initcall` notifier and `sunxi_sram` uses a built-in platform driver probe.

## Risks
The Makefile is small, but a symbol or object mismatch would remove critical platform setup from Allwinner builds.

## Test/build signals
Expected build output includes `sunxi_mbus.o` and `sunxi_sram.o` for default `ARCH_SUNXI` builds. Disabled symbols should omit the objects without unresolved references.
