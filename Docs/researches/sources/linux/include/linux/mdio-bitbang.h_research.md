# Research: sources/linux/include/linux/mdio-bitbang.h

## Purpose
Declares the bit-banged MDIO bus support interface for controllers that implement MDIO transactions using GPIO-like callbacks instead of dedicated hardware.

## Important APIs/Data Structures
- `struct mdiobb_ctrl` holds callbacks for setting MDC, MDIO direction/data, reading MDIO, optional override operations, and operation-private data.
- `alloc_mdio_bitbang()` creates an `mii_bus` backed by bit-bang operations.
- `free_mdio_bitbang()` releases the allocated bus.

## Control Flow
A controller driver fills callback operations, allocates an MDIO bus, registers it with the PHY/MDIO core, and the bitbang layer toggles callbacks to implement MDIO read/write cycles. Freeing occurs after bus unregister.

## Dependencies
Forward-declares `struct mii_bus`; callback implementations depend on GPIO/MMIO primitives supplied by the controller driver.

## Integration Points
Integrates simple MDIO-capable hardware with the generic MDIO/PHY framework. It is a transport implementation used below PHY drivers and above platform-specific pin control.

## Risks
Timing and direction changes must match MDIO electrical requirements. Callbacks may run under MDIO bus locking contexts, so they must avoid inappropriate sleeping. Incorrect read/write turnaround can break all PHY communication on the bus.

## Test/Build Signals
Build coverage comes from bit-bang MDIO controller drivers. Runtime signals include successful PHY discovery, stable Clause 22 register reads/writes, and no bus contention during MDIO direction changes.
