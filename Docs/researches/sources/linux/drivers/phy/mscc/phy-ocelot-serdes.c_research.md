# Research: sources/linux/drivers/phy/mscc/phy-ocelot-serdes.c

## Purpose
This driver exposes Microsemi Ocelot SerDes macros as generic PHYs and programs the HSIO SerDes mux and macro control blocks for Ethernet modes. It supports SGMII and QSGMII initialization paths for 1G and 6G SerDes macros, while PCIe appears in the mux table but is not supported by `set_mode()`.

## Important APIs/Data Structures
`struct serdes_ctrl` owns the HSIO regmap and the array of PHY objects. `struct serdes_macro` is per-PHY private data containing the macro index, selected port, and back-pointer to the controller. `struct serdes_mux` describes legal combinations of SerDes index, port, generic PHY mode, PHY interface submode, HSIO mask, and HSIO mux value.

Important functions include `serdes_set_mode()`, `serdes_simple_xlate()`, `serdes_init_s1g()`, `serdes_init_s6g()`, and the MCB read/write helpers for 1G and 6G blocks.

## Control Flow
Probe allocates controller state, obtains the HSIO regmap from the parent syscon or an IORESOURCE_REG fallback, creates one generic PHY for each `SERDES_MAX` macro, stores the controller as device data, and registers a custom OF xlate function.

Consumers request PHYs with two OF arguments: port and SerDes index. `serdes_simple_xlate()` locates the requested macro, rejects busy non-QSGMII mappings, assigns the port, and returns the PHY. Later, `set_mode()` searches `ocelot_serdes_muxes` for a matching macro, mode, submode, and port rule, updates `HSIO_HW_CFG`, then initializes either the 1G or 6G macro. Initialization uses MCB read/update/commit operations, register bit updates, and calibration delays.

## Dependencies
The driver depends on regmap, syscon, OF platform infrastructure, generic PHY APIs, Ocelot HSIO register macros from `<soc/mscc/ocelot_hsio.h>`, and PHY binding constants from `<dt-bindings/phy/phy-ocelot-serdes.h>`.

## Integration Points
The OF compatible is `mscc,vsc7514-serdes`. Consumers integrate through `of_phy_provider_register()` with `serdes_simple_xlate()`. Hardware integration is through the HSIO regmap, especially `HSIO_HW_CFG`, MCB address/config registers, and 1G/6G SerDes configuration registers.

## Risks
Mode support is intentionally narrow: `serdes_set_mode()` currently rejects non-Ethernet modes even though a PCIe mux entry exists. Port ownership is tracked only in driver memory, so incorrect or repeated OF references can return `-EBUSY`. The register programming sequences rely on fixed delays and polling timeouts; failures may present as link bring-up issues rather than obvious probe errors.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_PHY_OCELOT_SERDES`, syscon, and Ocelot HSIO definitions. Runtime signals include probe regmap acquisition, valid two-argument PHY translation, successful `set_mode()` for SGMII and QSGMII, no MCB polling timeout, and working Ethernet link establishment through configured ports.
