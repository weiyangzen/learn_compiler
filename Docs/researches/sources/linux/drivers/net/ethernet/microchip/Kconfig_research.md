# Research: sources/linux/drivers/net/ethernet/microchip/Kconfig

## Purpose

This Kconfig file defines the Microchip Ethernet vendor menu and the build-time configuration symbols for several Microchip network drivers. In this subset it directly controls ENC28J60, ENC28J60 write verification, ENCX24J600, and LAN743X options, then includes additional Microchip subdirectory Kconfig files.

## Important APIs/Data Structures

- `config NET_VENDOR_MICROCHIP` is the vendor gate. It is a boolean, defaults to `y`, and controls whether Microchip-specific driver prompts are visible.
- `config ENC28J60` is a tristate option for the Microchip ENC28J60 SPI Ethernet chip. It depends on `SPI` and selects `CRC32`.
- `config ENC28J60_WRITEVERIFY` is a boolean debug option that depends on `ENC28J60`; it enables write verification after buffer writes.
- `config ENCX24J600` is a tristate option for Microchip ENC424J600/ENC624J600 SPI Ethernet chips. It depends on `SPI`.
- `config LAN743X` is a tristate option for LAN743x and PCI11x1x PCIe Ethernet devices. It depends on `PCI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `FIXED_PHY`, `CRC16`, `CRC32`, and `PHYLINK`.
- `source` statements include `lan865x`, `lan966x`, `sparx5`, `vcap`, and `fdma` Kconfig fragments under the Microchip subtree.

## Control Flow

The Kconfig flow first declares `NET_VENDOR_MICROCHIP`. If it is enabled, the enclosed driver options become available. Selecting `ENC28J60` allows the write-verify debug option to appear. Selecting any tristate driver symbol causes the corresponding Makefile entry to include that driver object or subdirectory in the build when dependencies are satisfied.

## Dependencies

ENC28J60 and ENCX24J600 depend on SPI support. ENC28J60 additionally selects CRC32 because the driver uses Ethernet multicast hash support. LAN743X depends on PCI and optional PTP clock infrastructure and selects several PHY/checksum helper symbols. The sourced sub-Kconfig files define their own dependencies outside this file.

## Integration Points

The symbols in this file are consumed by `sources/linux/drivers/net/ethernet/microchip/Makefile`. Specifically, `CONFIG_ENC28J60`, `CONFIG_ENCX24J600`, and `CONFIG_LAN743X` map to the object lists for those drivers, while the sourced subdirectory symbols map to subdirectory builds. This file is also integrated into the wider Linux networking Kconfig hierarchy through the parent Ethernet vendor menu.

## Risks

- The help text for `ENC28J60` says `EN28J60`, which appears to omit the `C` from the chip name and could confuse users.
- The indentation for `ENCX24J600` help uses spaces inconsistently with the surrounding tab style; Kconfig usually tolerates this when structurally valid, but it is a maintenance signal.
- Selecting `ENC28J60_WRITEVERIFY` can add SPI readback overhead and is described as a debugging option.
- Vendor gating means disabling `NET_VENDOR_MICROCHIP` hides all options in this file without directly changing kernel code.

## Test/Build Signals

- `CONFIG_NET_VENDOR_MICROCHIP=y` should expose all enclosed prompts.
- `CONFIG_ENC28J60=m` should build the ENC28J60 module when SPI is enabled and CRC32 is selected.
- `CONFIG_ENCX24J600=m` should build the ENCX24J600 driver and its regmap helper when SPI is enabled.
- `CONFIG_LAN743X=m` should build LAN743X objects when PCI and PTP optional clock prerequisites are met.
- A Kconfig parser run or kernel configuration pass is the primary validation signal for prompt structure and dependencies.
