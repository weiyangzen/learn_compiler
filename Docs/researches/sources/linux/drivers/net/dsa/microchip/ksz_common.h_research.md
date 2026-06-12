# Research: sources/linux/drivers/net/dsa/microchip/ksz_common.h

## Purpose
`ksz_common.h` defines the shared model, operation contracts, register abstractions, chip classifiers, and common register constants for the Microchip KSZ DSA driver. It is the main internal interface between bus frontends, common DSA logic, chip-family implementations, DCB, and PTP code.

## Important APIs/Data Structures
- `struct ksz_device` is the driver-wide switch object. It holds DSA state, platform data, chip metadata, locks, regmaps, IRQ state, reset GPIO, VLAN cache, port array, MIB work, mirroring masks, PTP data, switch MAC tracking, HSR state, PHY address mapping, and optional parent MDIO bus.
- `struct ksz_port` stores per-port runtime state including learning/isolation/STP/link mode, MIB data, interface and RGMII delay values, IRQ data, PCS pointer, optional PTP timestamp state, and manual flow-control state.
- `struct ksz_chip_data` captures immutable per-chip capabilities: register maps, masks, shifts, supported interfaces, internal PHY layout, queue/IPM counts, PTP support, register access tables, and operation tables.
- `struct ksz_dev_ops` is the chip-family backend contract for setup, teardown, address calculation, VLAN/FDB/MDB/mirror operations, PHY access, MIB reads, phylink, PME/WoL, tc CBS, CPU-port setup, reset/init/exit, and PCS creation.
- Inline helpers implement regmap access (`ksz_read8/16/32/64`, `ksz_write8/16/32/64`, `ksz_rmw8/16/32`) and port-relative access (`ksz_pread*`, `ksz_pwrite*`, `ksz_prmw*`).
- Classifier helpers such as `ksz_is_ksz87xx()`, `ksz_is_ksz88x3()`, `is_ksz8()`, `is_lan937x()`, and SGMII helpers centralize family checks.
- `KSZ_REGMAP_TABLE` and `KSZ8463_REGMAP_TABLE` generate bus regmap configurations used by SPI code.

## Control Flow
Most code includes this header to agree on the same `ksz_device` and `ksz_port` layout. Bus frontends create regmaps and call exported lifecycle functions declared here. Common DSA code reads chip metadata, uses classifier helpers to select behavior, and calls `dev_ops`. Chip-specific files implement `dev_ops` methods and use the inline register helpers to access global and port-relative registers.

The header also gates PTP members in `struct ksz_port` through `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` by including `ksz_ptp.h`, so common structures compile both with full timestamp support and with stubbed PTP support.

## Dependencies
- Linux headers for DSA, regmap, PHY, PCS XPCS, IRQ, mutexes, Ethernet helpers, and platform data.
- Local `ksz_ptp.h` for `struct ksz_ptp_data` and timestamp callback declarations.
- Register constants such as chip IDs, PME bits, interrupt register offsets, MTU limits, drive-strength values, and tc/CBS register fields are consumed by `ksz_common.c`, `ksz_spi.c`, `ksz_dcb.c`, and family-specific files.

## Integration Points
- Bus frontends consume `ksz_switch_alloc()`, `ksz_switch_register()`, `ksz_switch_remove()`, `ksz_switch_shutdown()`, and PM wrappers.
- Family-specific drivers populate `ksz_dev_ops` and `ksz_chip_data`.
- DCB and PTP code rely on `ksz_device`, `ksz_port`, `ksz_irq`, and register helper functions.
- Regmap table macros are instantiated by `ksz_spi.c` to configure access protocol variants.

## Risks
- Structure layout changes can affect multiple compilation modes, especially the conditional PTP fields in `struct ksz_port`.
- `ksz_dev_ops` additions require every relevant chip-family operation table to be audited for NULL handling or implementation.
- Inline register helpers assign output values even after regmap errors; callers must respect returned errors.
- Chip-family classifier helpers are used for behavior selection throughout the driver; missing a new chip ID can silently choose the wrong path.
- Regmap macro parameters encode SPI command layout and endian behavior; incorrect width/alignment flags break all register access for a family.

## Test/Build Signals
- A successful build with and without `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` verifies conditional structure/API compatibility.
- Bus frontend builds validate the regmap macros and lifecycle declarations.
- Runtime probe across at least one KSZ8, one KSZ9477-family, and one LAN937x device is the strongest signal that classifier helpers, metadata, and `dev_ops` contracts remain coherent.
