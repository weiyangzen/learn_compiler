# Research: sources/linux/drivers/net/phy/intel-xway.c

## Purpose
`intel-xway.c` supports Intel/Lantiq XWAY GPHY variants, including PHY11G and PHY22F revisions and integrated xRX versions. It provides RGMII delay configuration, default LED setup, LED hardware trigger offload, interrupt handling, an autonegotiation erratum workaround for older revisions, and generic PM integration.

## Important APIs and Data Structures
- `xway_gphy[]` lists ten PHY IDs with shared callback sets and revision-specific names.
- `xway_internal_delay[]` maps delay indexes to picoseconds for RGMII RX/TX skew fields in `XWAY_MDIO_MIICTRL`.
- MII registers `XWAY_MDIO_IMASK`, `XWAY_MDIO_ISTAT`, and `XWAY_MDIO_LED` control interrupts and direct/integrated LED behavior.
- Vendor MMD LED registers (`XWAY_MMD_LEDCH`, `XWAY_MMD_LEDCL`, `XWAY_MMD_LEDxH/L`) configure per-LED constant, blink, and pulse modes.
- `supported_triggers` defines the netdev LED trigger combinations accepted by hardware offload.

## Control Flow
- `xway_gphy_config_init()` masks interrupts, applies default LED configuration when no `leds` child node is present, clears pending interrupts, and configures RGMII delay.
- `xway_gphy_rgmii_init()` warns if plain `rgmii` mode has strapped delays, and programs RX/TX delay fields for RGMII_ID/RXID/TXID using `phy_get_internal_delay()` defaults of 2 ns when properties are absent.
- `xway_gphy14_config_aneg()` sets the multi-port-device advertise bit as an erratum workaround for revisions before 1.5, then calls generic autonegotiation.
- Interrupt configuration acknowledges pending events, writes a mask containing link-state and auto-downspeed events when enabled, and clears/acknowledges when disabled.
- LED brightness control switches an LED into direct-access mode for manual state. Hardware trigger setup writes per-LED H/L MMD registers and re-enables integrated LED function.
- LED hardware control rejects pure TX/RX activity without a link trigger because the hardware cannot express that combination.

## Dependencies
- Phylib generic autonegotiation, suspend/resume, interrupts, LED callbacks, RGMII helpers, and internal-delay parsing.
- OF only for detecting whether a `leds` child node exists; when present, the default LED setup is skipped.
- Vendor MMD access under `MDIO_MMD_VEND2`.

## Integration Points
- Device tree `phy-mode` and optional `*-internal-delay-ps` properties control RGMII timing.
- Child `leds` nodes allow the LED framework to own configuration rather than the driver's default setup.
- LED offload integrates through phylib LED callbacks and supports link speed plus TX/RX pulse combinations.
- Older PHY revisions integrate an autonegotiation workaround not used on v1.5/v1.6 and xRX entries.

## Risks
- Plain `rgmii` with strapped delays is preserved for compatibility and only warns, so existing misdescribed boards may keep nonstandard timing.
- `XWAY_GPHY_MAX_LEDS` is three even though the base LED register has four bits; LED3 is intentionally left mostly to reset/default behavior.
- `xway_gphy_led_hw_control_get()` ORs into `*rules` without clearing it first, so callers must pass a zeroed rule mask or stale bits can remain.
- LED trigger expressiveness is limited by the hardware; unsupported trigger combinations return `-EOPNOTSUPP`.
- Default LED configuration is skipped solely by presence of a `leds` child node, not by validating its contents.

## Test and Build Signals
- Build should compile all PHY ID table entries and LED callback paths.
- Runtime validation should cover RGMII delay warnings/programming, default LED setup with and without an OF `leds` node, manual LED brightness, hardware LED trigger get/set, interrupt enable/handler behavior, and autonegotiation on pre-1.5 devices.
