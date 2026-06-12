# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_mdio.c

## Purpose
This file implements ENETC MDIO bus read/write operations for Clause 22 and Clause 45 PHY access, allocates minimal ENETC hardware wrappers for MDIO-only devices, and defines the shared MDIO erratum lock.

## Important APIs and Data Structures
- `enetc_mdio_read_c22()` / `enetc_mdio_write_c22()` implement Clause 22 operations.
- `enetc_mdio_read_c45()` / `enetc_mdio_write_c45()` implement Clause 45 operations.
- `struct enetc_mdio_priv` carries `struct enetc_hw *hw` and the selected MDIO base offset.
- `enetc_hw_alloc()` allocates `struct enetc_hw` with only `hw->port` set.
- `enetc_mdio_lock` is exported for the ERR050089 workaround used by accessors in `enetc_hw.h`.

## Control Flow
Each MDIO operation programs `ENETC_MDIO_CFG` for C22 or C45, waits for the controller to become idle, writes port/device/register information, and then writes data or initiates a read. Reads poll for completion, check `MDIO_CFG_RD_ER`, and return `0xffff` for missing PHY response.

`enetc_mdio_wait_complete()` uses `readx_poll_timeout()` around `enetc_mdio_is_busy()`. Register access goes through MDIO-specific accessors, which take the write side of the erratum lock when enabled.

## Dependencies
- Uses Linux MDIO, OF MDIO, iopoll, and ENETC PF/header definitions.
- Depends on `enetc_port_rd_mdio()` / `enetc_port_wr_mdio()` from `enetc_hw.h`.
- External users allocate and register `mii_bus` instances, then assign these callbacks.

## Integration Points
- Used by PF internal/external MDIO bus creation in `enetc_pf_common.c`.
- Used by standalone PCI MDIO devices in `enetc_pci_mdio.c`.
- Phylink and PHY drivers call these callbacks through the Linux MDIO bus layer.
- The exported lock/static-key pairing coordinates with the PCI MDIO driver's ERR050089 enable/disable logic.

## Risks
- MDIO clock divider and hold constants are fixed; unsupported clocking environments may fail PHY access.
- Read errors return `0xffff`, which is conventional for absent PHYs but can hide bus issues if not logged at higher levels.
- Timeouts are 10 ms; slow or wedged hardware returns an error to PHY stack users.
- Correct erratum protection depends on all MDIO accesses using the MDIO-specific accessors.

## Test and Build Signals
- Build should cover MDIO functions linked into PF and PCI MDIO users.
- Runtime tests should cover C22 and C45 PHY reads/writes, absent PHY reads, timeout paths, external and internal MDIO bus registrations, and concurrent MDIO plus normal ENETC register access on LS1028A erratum hardware.
