# Research: sources/linux/drivers/net/ethernet/ibm/emac/rgmii.c

## Purpose

`rgmii.c` implements the RGMII bridge helper for IBM 4xx EMAC systems. It configures bridge function-enable and speed-select registers, arbitrates optional MDIO access, and exposes bridge registers for ethtool dumps.

## Important APIs/Data Structures

- `rgmii_valid_mode()` accepts RGMII variants, GMII, MII, TBI, and RTBI.
- `rgmii_mode_mask()` translates a PHY interface mode and input index into the FER field.
- `rgmii_attach()` enables an input in the requested mode and increments `users`.
- `rgmii_set_speed()` updates the SSR field for 10/100/1000.
- `rgmii_get_mdio()` and `rgmii_put_mdio()` set and clear the per-input MDIO select bit when `EMAC_RGMII_FLAG_HAS_MDIO` is present.
- `rgmii_probe()` allocates `struct rgmii_instance`, maps registers, detects MDIO support, disables inputs, and publishes driver data.

## Control Flow

The EMAC core registers this platform driver during module init when RGMII support is built. Probe initializes the bridge and leaves inputs disabled. During EMAC probe, `rgmii_attach()` validates the configured channel and PHY mode, enables the input, and records usage. During link configuration, `rgmii_set_speed()` tracks the negotiated speed. MDIO operations in `core.c` bracket STACR transactions with `rgmii_get_mdio()` and `rgmii_put_mdio()` when the bridge owns MDIO routing. Remove is handled implicitly by platform-driver teardown, while EMAC detach disables the input.

## Dependencies

The file depends on platform/OF APIs, MMIO big-endian access, PHY mode helpers, local EMAC register context, and debug macros. Axon compatibility receives hard-coded MDIO support.

## Integration Points

`core.c` attaches/detaches the bridge through phandles, calls speed changes during `emac_configure()`, and includes RGMII register dumps in ethtool output when the EMAC feature bit is set.

## Risks

FER and SSR bit positions are indexed by input and assume valid device-tree channel values. MDIO get/put locks across the EMAC MDIO transaction, so imbalance can deadlock all bridge users. Axon support is noted as incomplete in comments. There is no remove callback, so user counts must be unwound by EMAC detach before driver teardown.

## Test/Build Signals

Build requires `CONFIG_IBM_EMAC_RGMII`. Runtime signals include RGMII initialization logs, attach notices showing input and PHY mode, successful MDIO reads through bridge routing, speed changes reflected in SSR, and ethtool register dumps containing the RGMII component.
