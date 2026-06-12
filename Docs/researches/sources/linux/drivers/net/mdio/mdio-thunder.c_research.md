# Research: sources/linux/drivers/net/mdio/mdio-thunder.c

## Purpose
Cavium ThunderX PCI MDIO bus driver. It discovers child MDIO controller windows below a PCI function, maps BAR0 once, enables each supported SMI block, and registers each child as an OF-described `mii_bus` using the shared Cavium MDIO accessors.

## Important APIs/Data Structures
`struct thunder_mdiobus_nexus` owns the mapped BAR0 pointer and up to four `struct cavium_mdiobus *` entries. Each bus embeds a `struct mii_bus` allocated with `devm_mdiobus_alloc_size()`. The driver binds through `struct pci_driver`, `struct pci_device_id`, and Cavium helpers from `mdio-cavium.h`: `oct_mdio_writeq()`, `cavium_mdiobus_read_c22()`, `cavium_mdiobus_write_c22()`, `cavium_mdiobus_read_c45()`, and `cavium_mdiobus_write_c45()`.

## Control Flow
Probe allocates nexus state, enables the PCI device with managed PCI helpers, requests BAR regions, maps BAR0, then iterates firmware child nodes. For each OF child it translates address resource 0, allocates a `mii_bus`, derives the controller register base from BAR0 plus the resource offset, writes `SMI_EN`, fills the bus name/id/parent and Clause 22/45 callbacks, then calls `of_mdiobus_register()`. Removal iterates the stored bus pointers, unregisters each MDIO bus, disables the SMI block by writing zero to `SMI_EN`, and clears PCI driver data.

## Dependencies
The file depends on PCI managed resource APIs, OF child-node and address translation APIs, phylib MDIO registration, and the Cavium shared MDIO register definitions/access routines. It only handles OF child nodes even though it includes ACPI headers.

## Integration Points
It plugs into the MDIO subsystem through `of_mdiobus_register()` and exposes child PHYs/devices described by device tree. Ethernet drivers consuming those PHY nodes rely on the buses registered here. The common Cavium MDIO implementation supplies actual transaction semantics, so this file is mainly ThunderX PCI discovery and register-window setup.

## Risks
Probe returns success even if a child allocation or registration fails after partial setup, so callers must tolerate fewer buses than firmware describes. The fixed four-bus array means extra children are ignored. Non-OF firmware children stop the discovery loop. Offset arithmetic assumes the child resource falls within BAR0.

## Test/Build Signals
Build coverage comes from the ThunderX MDIO PCI driver and shared Cavium MDIO objects. Runtime signals include successful PCI probe for vendor Cavium device `0xa02b`, `Added bus at ...` logs, registered MDIO bus IDs based on child resource starts, visible PHY devices from `of_mdiobus_register()`, and SMI disable/unregister on driver removal.
