# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_mdio.c

## Purpose

This file creates a software MDIO Clause 45 bus for the FBNIC PMA/PMD and PCS blocks. It adapts phylink/XPCS MDIO access to FBNIC CSR space and synthesizes PMD registers that are not directly exposed as normal PHY hardware.

## Important APIs/Data Structures

- `fbnic_mdiobus_create(struct fbnic_dev *fbd)` allocates, configures, and registers a managed `mii_bus`.
- `fbnic_mdio_read_c45()` and `fbnic_mdio_write_c45()` dispatch Clause 45 accesses by MMD device number.
- `fbnic_mdio_read_pmd()` synthesizes PMA/PMD identification, device support, reset-ready status, and RX detect status.
- `fbnic_mdio_read_pcs()` and `fbnic_mdio_write_pcs()` translate XPCS-style vendor register pages into FBNIC PCS CSR offsets.
- `DW_VENDOR`, `FBNIC_PCS_VENDOR`, and `FBNIC_PCS_ZERO_MASK` implement register-page filtering and remapping.

## Control Flow

Phylink creation later calls `xpcs_create_pcs_mdiodev()` on the registered bus. Reads for `MDIO_MMD_PMAPMD` go to the synthesized PMD path, while reads and writes for `MDIO_MMD_PCS` go to CSR-backed PCS access. Other MMDs return zero. The bus is configured with `phy_mask = ~0`, so generic PHY auto-probing is disabled and the PCS is added manually.

## Dependencies

The file depends on the kernel MDIO framework, `pcs-xpcs` IDs and helpers, `fbnic.h` for CSR access and device state, and `fbnic_netdev.h` for AUI/PMD state definitions. It reads `fbn->aui` from netdev-private data when reporting lane detection.

## Integration Points

- PCI probe calls `fbnic_mdiobus_create()` before `fbnic_netdev_alloc()` creates phylink.
- `fbnic_phylink_create()` consumes `fbd->mdio_bus` to create the XPCS `phylink_pcs`.
- PMD RX detect reporting is tied to the MAC PMD state machine and only reports lanes after `FBNIC_PMD_SEND_DATA`.

## Risks

- The PCS address bounds differ between read and write paths: reads allow `addr < 2`, while writes skip only `addr > 2`. That is intentional-looking for 50R2 access but should be reviewed carefully for off-by-one behavior.
- Synthetic PMD values must stay aligned with XPCS/phylink expectations. Incorrect IDs or capability bits can prevent PCS creation or misreport link.
- Vendor-page remapping relies on bit toggling in `regnum`; future register map changes can make reserved-register filtering too broad or too narrow.

## Test/Build Signals

- Build with `CONFIG_MDIO` and `CONFIG_PCS_XPCS` dependencies available through the driver configuration.
- Runtime success is visible when `fbnic_mdiobus_create()` registers without error and `xpcs_create_pcs_mdiodev()` succeeds.
- Useful tests include phylink initialization across 25G, 50G, and 100G firmware modes, plus MDIO debug logs for PMD/PCS reads and writes.
