# Research: sources/linux/drivers/net/ethernet/adi/Makefile

## Purpose
This Makefile maps the ADIN1110 Kconfig symbol to its network driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADIN1110) += adin1110.o` is the only build rule.

## Control Flow
Kbuild enters this directory when the parent Ethernet Makefile includes `adi/` through `CONFIG_NET_VENDOR_ADI`. It compiles `adin1110.o` only when `CONFIG_ADIN1110` is enabled.

## Dependencies
The file depends on Kbuild and the `ADIN1110` symbol from `adi/Kconfig`. It assumes `adin1110.c` exists locally.

## Integration Points
It connects the Analog Devices Kconfig option to the SPI MAC-PHY implementation.

## Risks
Object or symbol renames require synchronized Makefile changes. Parent vendor gating means the rule is unreachable if `CONFIG_NET_VENDOR_ADI` is disabled.

## Test/Build Signals
With `CONFIG_NET_VENDOR_ADI=y` and `CONFIG_ADIN1110=m`, the build should produce `adin1110.ko`. Built-in selection should link `adin1110.o` into the Ethernet driver set.
