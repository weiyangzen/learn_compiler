# Research: sources/linux/drivers/net/phy/Kconfig

## Purpose

This Kconfig file defines the selectable Linux PHY layer infrastructure and the individual Ethernet PHY driver options under `drivers/net/phy`. It gates the core phylib/phylink features, optional helper subsystems, and vendor-specific PHY drivers that become build inputs through the matching Makefile symbols.

## Important APIs/Data Structures

- `PHYLINK`, `PHYLIB`, `SWPHY`, `PHY_PACKAGE`, `SFP`, `FIXED_PHY`, and `RUST_PHYLIB_ABSTRACTIONS` are the core infrastructure symbols.
- `LED_TRIGGER_PHY` and `PHYLIB_LEDS` expose LED-trigger and LED-class integration points for PHY drivers.
- `OPEN_ALLIANCE_HELPERS` is a helper library selector for automotive single-pair Ethernet drivers.
- Driver symbols in this subset include `AS21XXX_PHY`, `AIR_EN8811H_PHY`, `AMD_PHY`, `ADIN_PHY`, `ADIN1100_PHY`, `AQUANTIA_PHY` through a sourced sub-Kconfig, `AX88796B_PHY`, `AX88796B_RUST_PHY`, `BCM_CYGNUS_PHY`, and `BCM_NET_PHYLIB`.
- Several symbols use dependency and selection constraints, for example `BCM_CYGNUS_PHY` depends on `ARCH_BCM_IPROC || COMPILE_TEST` and `MDIO_BCM_IPROC`, and selects `BCM_NET_PHYLIB`.

## Control Flow

Configuration starts with `PHYLINK`, which selects `PHYLIB` and `SWPHY` when enabled. `PHYLIB` opens the main menu, then core helper symbols are declared before the large "MII PHY device drivers" block. The file sources vendor subdirectories such as `drivers/net/phy/aquantia/Kconfig`, `qcom/Kconfig`, and `realtek/Kconfig` to keep family-specific options separate.

## Dependencies

This file depends on the kernel Kconfig language and symbols from broader subsystems such as `RUST`, `I2C`, `HWMON`, `LEDS_CLASS`, `LEDS_TRIGGERS`, `PTP_1588_CLOCK_OPTIONAL`, `MACSEC`, and architecture or MDIO-controller symbols.

## Integration Points

Every symbol declared here feeds `sources/linux/drivers/net/phy/Makefile`. Selection also controls helper availability: Broadcom drivers select `BCM_NET_PHYLIB`, Airoha selects `PHY_COMMON_PROPS`, and Rust PHY drivers require the Rust phylib abstraction layer.

## Risks

Misstated dependencies can produce drivers without required helper code or hide valid compile-test coverage. The `AX88796B_RUST_PHY` bool changes which implementation backs `AX88796B_PHY`, so dependency drift can silently change the selected driver language. Helper symbols such as `BCM_NET_PHYLIB` are tristate but have no prompt, so they rely on selecting drivers to be reachable.

## Test/Build Signals

The primary signal is Kconfig resolution for combinations such as built-in `PHYLIB`, module PHY drivers, `COMPILE_TEST`, Rust-enabled builds, and `HWMON=n`. A successful `olddefconfig` or `allmodconfig` reaching the matching Makefile objects confirms that the dependency graph is coherent.
