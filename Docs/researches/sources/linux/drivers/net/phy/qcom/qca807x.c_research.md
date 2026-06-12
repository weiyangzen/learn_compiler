# Research: sources/linux/drivers/net/phy/qcom/qca807x.c

## Purpose
`qca807x.c` implements Qualcomm QCA8072 and QCA8075 PHY support, including package-wide PSGMII/QSGMII configuration, copper/fiber combo-port handling, LED offload, optional LED-as-GPIO output, cable testing, WoL, tunables, and hardware statistics.

## Important APIs/Data Structures
- `struct qca807x_shared_priv` stores package mode and PQSGMII transmit drive strength shared across PHYs in a package.
- `struct qca807x_priv` stores per-PHY DAC policy flags and accumulated `qcom_phy_hw_stats`.
- `struct qca807x_gpio_priv` maps optional GPIO operations back to the PHY.
- LED callbacks support brightness, blink, hardware trigger validation/set/get, and reset for up to two LEDs.
- `qca807x_serdes_port_ops` exposes `.configure_mii` for combo/fiber mode switching.

## Control Flow
Probe joins the PHY package, runs one-time package property parsing, allocates per-PHY state, reads DT DAC policy booleans, optionally registers a GPIO controller, and marks combo-port fiber support when the chip configuration indicates that mode is available. One-time package config validates the requested package mode, locks the MDIO bus, programs QSGMII/PSGMII mode, resets the PQSGMII analog block, applies the AZ workaround, sets TX drive strength, and disables PSGMII self-test hibernation.

Per-PHY config enables shared qcom counters and programs DAC power-save policy from DT flags. Status reading selects fiber Clause 37 status or shared AT803x copper status depending on the current port. Fiber/copper switching is handled through `qca807x_configure_serdes()`, which changes package mode, enables fiber mode auto-detection, updates `phydev->port`, and selects the copper/fiber register bank. Cable-test start is cheap and the shared QCA808x cable-test status helper performs the time-consuming work later.

## Dependencies
- Uses phylib, PHY package helpers, OF properties, GPIO library when enabled, PHY port infrastructure, ethtool LED trigger bits, and shared qcom helpers from `qcom.h`.
- Includes local `../phylib.h` and common qcom register/helper definitions.

## Integration Points
- Registers QCA8072 and QCA8075 `phy_driver` entries through `module_phy_driver()`.
- Integrates with PHY package infrastructure so one package-level configuration is applied once across several PHY addresses.
- Exposes optional GPIO lines when the device-tree node has `gpio-controller`.
- Exposes fiber-capable MII port operations and link modes for combo/SFP style integration.
- Uses shared `at803x_*` helpers for interrupts, tunables, WoL, and copper status, and shared `qcom_phy_*` helpers for stats.

## Risks
- Package configuration touches global addresses and must be serialized on the MDIO bus; wrong mode or drive-strength values can affect all ports in the package.
- LED register meaning differs between copper and fiber ports, so trigger masks must follow `phydev->port`.
- Optional GPIO output reuses LED force registers, which can conflict with normal LED control.
- Combo-port detection depends on chip configuration reads during probe.
- DT property validation for package mode and transmit drive strength is strict; bad board data prevents probe.

## Test/Build Signals
- Build requires `CONFIG_QCA807X_PHY`, `CONFIG_OF_MDIO`, and `CONFIG_PHY_PACKAGE`; GPIO paths need `CONFIG_GPIOLIB`.
- Runtime coverage should include QCA8072 and QCA8075 IDs, PSGMII and QSGMII package modes, fiber/copper switching, optional GPIO registration, LED triggers, WoL, cable test, and ethtool hardware stats.
