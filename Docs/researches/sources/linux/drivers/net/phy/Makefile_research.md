# Research: sources/linux/drivers/net/phy/Makefile

## Purpose

This Makefile maps PHY Kconfig symbols to build objects and subdirectories. It assembles the core `libphy` object, optional infrastructure objects, and each vendor driver selected by the Kconfig file.

## Important APIs/Data Structures

- `libphy-y` names the core phylib objects: `phy.o`, `phy-c45.o`, `phy-core.o`, `phy_device.o`, `linkmode.o`, `phy_link_topology.o`, `phy_caps.o`, `mdio_bus_provider.o`, `phy_port.o`, and `mdio_device.o`.
- `libphy-$(CONFIG_...)` conditionally extends the phylib composite with `swphy.o`, `phy_led_triggers.o`, and `open_alliance_helpers.o`.
- `obj-$(CONFIG_...)` maps symbols to standalone driver objects or directories such as `adin.o`, `adin1100.o`, `air_en8811h.o`, `amd.o`, `aquantia/`, `as21xxx.o`, and `bcm-phy-lib.o`.
- The AX88796B block switches between `ax88796b_rust.o` and `ax88796b.o` based on `CONFIG_AX88796B_RUST_PHY`.

## Control Flow

The build first creates core infrastructure objects, then conditionally includes MDIO bus support, phylink, devres helpers, package helpers, SFP support, and timestamping. Driver object entries follow the Kconfig list. Subdirectories are entered when their config symbols or unconditional `obj-y` rules require them.

## Dependencies

The file depends on Kbuild composite-object rules and Kconfig symbols from `sources/linux/drivers/net/phy/Kconfig` and sourced vendor Kconfig files. Rust objects depend on the kernel Rust build infrastructure. Composite objects such as `nxp-c45-tja.o` are constructed from local object lists.

## Integration Points

This Makefile is the bridge between menu configuration and actual compilation. In this subset, it connects `CONFIG_AQUANTIA_PHY` to `aquantia/`, `CONFIG_BCM_NET_PHYLIB` to `bcm-phy-lib.o`, `CONFIG_BCM_CYGNUS_PHY` to `bcm-cygnus.o`, and `CONFIG_AIR_EN8811H_PHY` to `air_en8811h.o`.

## Risks

Kconfig and Makefile drift can leave a visible option that compiles no code or an object that is never selected. The Rust/C AX88796B conditional must stay aligned with the feature-equivalence claim in Kconfig. Helper library entries such as `bcm-phy-lib.o` must be selected by every consumer that calls exported helper symbols.

## Test/Build Signals

Useful signals are `make M=drivers/net/phy` under selected configs, `allmodconfig` coverage for every `obj-m` path, and link checks that composite objects such as `aquantia.o` include all referenced helper objects.
