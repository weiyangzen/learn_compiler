# Research: sources/linux/drivers/soc/Kconfig

## Purpose
Defines the top-level Kconfig menu for Linux SoC-specific drivers and includes the per-vendor SoC driver Kconfig files.

## Important APIs/data structures
The file contributes one `menu "SOC (System On Chip) specific Drivers"` block and a series of `source "drivers/soc/<vendor>/Kconfig"` statements. There are no C APIs or runtime data structures.

## Control flow
Kconfig processing enters the menu, loads each vendor Kconfig in order, then closes the menu. Selection and dependency resolution are delegated to the sourced files.

## Dependencies
Depends on the Kconfig parser and the presence of the referenced vendor Kconfig files. The listed sources include Amlogic, Apple, Aspeed, Atmel, Broadcom, Qualcomm, Renesas, Rockchip, and many other SoC families.

## Integration points
This is the root integration point that makes vendor SoC driver options visible under the kernel configuration UI. Build inclusion is then handled by `drivers/soc/Makefile`.

## Risks
Removing or misspelling a `source` line hides an entire vendor driver's configuration options. Ordering usually has low behavioral impact, but missing dependencies in child files can surface here as menu/config visibility issues.

## Test/build signals
`make menuconfig`, `make olddefconfig`, and allconfig builds are the primary signals. A broken source path fails Kconfig parsing before compilation.
