# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_mdio.c

## Purpose

This file implements internal MDIO and PCS access for SJA1105/SJA1110 devices. It exposes XPCS Clause 45 access for SERDES ports and registers optional SJA1110 100base-TX and 100base-T1 internal PHY MDIO buses described by device tree.

## Important APIs/Data Structures

- `sja1105_pcs_mdio_read_c45()` and `sja1105_pcs_mdio_write_c45()` access SJA1105R/S XPCS vendor MMD registers.
- `sja1110_pcs_mdio_read_c45()` and `sja1110_pcs_mdio_write_c45()` access SJA1110 PCS windows through per-port PCS bases and a bank register.
- `enum sja1105_mdio_opcode` describes SJA1110 100base-T1 MDIO command/address encodings.
- `sja1105_mdiobus_register()` and `sja1105_mdiobus_unregister()` are the public setup/teardown entry points used by main DSA setup.
- `struct sja1105_mdio_private` stores the back-pointer from `mii_bus` to `struct sja1105_private`.

## Control Flow

- PCS registration first checks whether the chip descriptor provides PCS MDIO callbacks. If so, it allocates a `mii_bus`, masks PHY auto-probing, registers it, and creates XPCS phylink PCS objects for SGMII or 2500BASE-X ports.
- SJA1105 PCS reads synthesize XPCS ID registers and otherwise map Clause 45 address as `(mmd << 16) | reg`.
- SJA1110 PCS reads/writes reject unavailable `pcs_base` ports, split the Clause 45 address into bank and offset, write the bank selector, then access the offset register.
- Optional child buses under an available `mdios` device-tree node are registered for `nxp,sja1110-base-tx-mdio` and `nxp,sja1110-base-t1-mdio` when chip register bases are present.
- Teardown unregisters base-T1, base-TX, then PCS buses and destroys per-port XPCS objects.

## Dependencies

- Includes `<linux/pcs/pcs-xpcs.h>` for XPCS PCS creation/destruction.
- Includes `<linux/of_mdio.h>` for OF MDIO bus registration.
- Includes `sja1105.h` for register descriptors, private state, SPI helpers, internal PHY constants, and MDIO private structure.
- All bus read/write callbacks use `sja1105_xfer_u32()` over the switch SPI transport.

## Integration Points

- `sja1105_main.c` calls `sja1105_mdiobus_register()` during switch setup after PTP registration and calls unregister during teardown.
- `sja1105_main.c` returns `priv->pcs[port]` from phylink `.mac_select_pcs`, so PCS objects created here directly participate in link configuration.
- `sja1105_spi.c` chip descriptors provide PCS callbacks and register base addresses for the supported chip variants.
- Device tree controls optional SJA1110 internal PHY buses through the `mdios` child and compatible child nodes.

## Risks

- SJA1110 PCS register offset `0xff` is reserved for the bank selector; accesses there are rejected and warned.
- Failure while creating one PCS must unwind previously created PCS objects and unregister the bus.
- Optional DT child nodes may be absent or disabled, which should be treated as no-op rather than failure.
- Base-T1 Clause 45 accesses require a two-step address/data sequence; interruption or wrong opcode encoding would target the wrong PHY register.

## Test/Build Signals

- Build signal: XPCS helpers, OF MDIO helpers, and chip descriptor callback fields must be available.
- Runtime signal: SGMII/2500BASE-X ports should get non-NULL `priv->pcs[port]` and phylink should be able to configure the XPCS.
- Device-tree signal: enabled SJA1110 base-TX/base-T1 child MDIO nodes should register named MII buses, while missing nodes should not fail switch setup.
- Hardware signal: reading `MII_PHYSID1/2` through the PCS bus should return the synthesized NXP XPCS IDs.
