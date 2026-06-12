# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_pci_mdio.c

## Purpose
This file implements a standalone PCI driver for ENETC/NETC central external MDIO devices. It maps the PCI BAR, creates an MDIO bus using ENETC MDIO callbacks, registers the bus from device tree, and toggles the LS1028A MDIO erratum static key for affected devices.

## Important APIs and Data Structures
- `enetc_pci_mdio_probe()` is the PCI probe path.
- `enetc_pci_mdio_remove()` unregisters the MDIO bus and releases PCI resources.
- `enetc_emdio_enable_err050089()` / `enetc_emdio_disable_err050089()` maintain the exported static key `enetc_has_err050089`.
- The `mii_bus` uses `enetc_mdio_read_c22`, `write_c22`, `read_c45`, and `write_c45`.

## Control Flow
Probe maps BAR0, allocates an `enetc_hw` wrapper, allocates a `mii_bus`, assigns callbacks and `ENETC_EMDIO_BASE`, performs FLR, enables PCI memory access, requests the BAR, enables the erratum workaround if needed, registers the OF MDIO bus, and stores the bus as PCI drvdata.

Remove unregisters the bus, disables the erratum workaround, unmaps the port registers, releases the BAR, and disables the PCI device.

## Dependencies
- Depends on MDIO helper APIs from `enetc_mdio.c`.
- Uses ENETC register definitions and `struct enetc_mdio_priv`.
- Uses PCI, OF MDIO, and Linux static-key APIs.

## Integration Points
- Matched by Freescale ENETC central MDIO device ID `0xee01` and NETC EMDIO vendor/device pair `0x1131:0xee00`.
- Provides PHY access for device-tree MDIO children outside a PF-owned MDIO bus.
- Coordinates with `enetc_hw.h` register accessors through `enetc_has_err050089`.

## Risks
- The driver calls `pci_iomap()` before `pci_enable_device_mem()` and later requests the region; this ordering matches the file but is sensitive to PCI resource behavior.
- Static key reference counting must match device lifetime; leaks would keep MDIO workaround overhead enabled globally.
- `pcie_flr()` resets the device during probe, which can affect preconfigured state.
- OF MDIO registration errors must unwind both PCI resources and the static key.

## Test and Build Signals
- Build should cover standalone MDIO as a PCI driver and linkage to shared MDIO callbacks.
- Runtime tests should verify C22/C45 PHY access through OF children, probe/remove cycles, erratum enable/disable logging on affected device ID, and error unwinding for missing BAR, failed PCI enable, and failed MDIO registration.
