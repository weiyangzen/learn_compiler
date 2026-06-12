# Research: sources/linux/drivers/net/dsa/ocelot/Kconfig

## Purpose

This Kconfig file declares the build-time configuration symbols for the Ocelot/Felix DSA drivers. It separates a shared Felix DSA library from concrete front-end drivers for external SPI-controlled Ocelot chips, PCIe Felix/VSC9959 on NXP LS1028A, and platform Seville/VSC9953.

## Important APIs/Data Structures

- `NET_DSA_MSCC_FELIX_DSA_LIB`: hidden tristate umbrella module selected by concrete drivers. It builds the common DSA glue in `felix.c`.
- `NET_DSA_MSCC_OCELOT_EXT`: user-visible tristate for external Ocelot switches controlled through SPI.
- `NET_DSA_MSCC_FELIX`: user-visible tristate for the VSC9959 Felix switch as a PCI function on NXP LS1028A.
- `NET_DSA_MSCC_SEVILLE`: user-visible tristate for the VSC9953 Seville switch as a platform device.

These are Kconfig symbols rather than C data structures, but they are important because the Makefile maps each symbol to a module object.

## Control Flow

Configuration flow is dependency-driven. Enabling `NET_DSA_MSCC_OCELOT_EXT`, `NET_DSA_MSCC_FELIX`, or `NET_DSA_MSCC_SEVILLE` selects `NET_DSA_MSCC_FELIX_DSA_LIB`, the Ocelot switch library, and the required DSA tag protocols. The concrete driver symbols also add bus and platform dependencies such as `SPI`, `PCI`, `HAS_IOMEM`, vendor selections, PTP optional support, MDIO helpers, PCS support, and scheduler support for taprio where needed.

## Dependencies

- External Ocelot depends on `NET_DSA`, `SPI`, `NET_VENDOR_MICROSEMI`, and `PTP_1588_CLOCK_OPTIONAL`; it selects `MDIO_MSCC_MIIM`, `MFD_OCELOT`, `MSCC_OCELOT_SWITCH_LIB`, the shared Felix library, and Ocelot DSA taggers.
- Felix/VSC9959 depends on `NET_DSA`, `PCI`, Microsemi and Freescale vendor options, `HAS_IOMEM`, optional PTP, and compatible taprio scheduling configuration; it selects the Ocelot switch library, shared Felix library, taggers, ENETC MDIO, and Lynx PCS.
- Seville depends on DSA, Microsemi vendor support, `HAS_IOMEM`, and optional PTP; it selects MSCC MDIO, Ocelot switch library, shared Felix library, taggers, and Lynx PCS.

## Integration Points

- The symbols are consumed by the local `Makefile`.
- Selected tag protocol symbols enable `ocelot` and `ocelot-8021q` tagging paths used by `felix.c`.
- Selected MDIO/PCS/MFD/Ocelot-library symbols provide APIs referenced by `felix.c`, `felix_vsc9959.c`, and `ocelot_ext.c`.

## Risks

- Missing `select` entries can produce link failures when a driver references shared Ocelot, tagger, MDIO, or PCS APIs.
- Overly broad dependencies can hide valid configurations; overly weak dependencies can expose unbuildable combinations.
- The Felix taprio dependency allows builds when `NET_SCH_TAPRIO=n`; this matters because the driver contains taprio offload code guarded by the traffic-control stack's build model.
- The hidden library is only selected by concrete drivers, so enabling it directly is not presented as a user workflow.

## Test/Build Signals

- Expected build mapping is `NET_DSA_MSCC_FELIX_DSA_LIB -> mscc_felix_dsa_lib.o`, `NET_DSA_MSCC_FELIX -> mscc_felix.o`, `NET_DSA_MSCC_OCELOT_EXT -> mscc_ocelot_ext.o`, and `NET_DSA_MSCC_SEVILLE -> mscc_seville.o`.
- Configuration tests should cover module and built-in combinations for the three concrete drivers.
- Link tests should confirm selected dependencies provide Ocelot switch library, DSA tagger, MDIO, MFD, and PCS symbols.
