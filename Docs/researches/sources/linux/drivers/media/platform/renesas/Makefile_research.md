# Research: sources/linux/drivers/media/platform/renesas/Makefile

## Purpose
This Makefile wires Renesas media platform driver subdirectories and config-gated single-file drivers into Kbuild.

## Important APIs/data structures
The unconditional subdirectory recursion entries are `rcar-isp/`, `rcar-vin/`, `rzg2l-cru/`, `rzv2h-ivc/`, and `vsp1/`. Config-gated objects include `rcar-csi2.o`, `rcar_drif.o`, `renesas-ceu.o`, `rcar-fcp.o`, `rcar_fdp1.o`, `rcar_jpu.o`, and `sh_vou.o`.

## Control flow
Kbuild enters each listed subdirectory, where local Makefiles apply their own symbols. In this directory, each `obj-$(CONFIG_...)` line includes a single-driver object when the matching Kconfig symbol is enabled.

## Dependencies
The Makefile depends on symbols defined in `renesas/Kconfig` and sourced child Kconfigs. It also depends on the listed source files and child directories being present.

## Integration points
This is the build counterpart to the Renesas Kconfig file. It maps user-selected driver symbols to compiled objects for capture, CSI-2, SDR, mem2mem, and output support.

## Risks
Symbol/object mismatches cause drivers not to build when selected or produce unresolved configuration behavior. Unconditional recursion means missing child directories break builds even when their internal drivers are disabled. Adding a new Renesas media driver requires updating this Makefile and likely Kconfig.

## Test/build signals
With individual Renesas symbols enabled as modules, Kbuild should emit the corresponding `.ko` files or child module outputs. `make drivers/media/platform/renesas/` should recurse into all child directories and compile only config-enabled single-file objects.
