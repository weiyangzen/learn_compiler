# Research: sources/linux/include/linux/mdio/mdio-mscc-miim.h

## Purpose
Declares setup for Microsemi/MSCC MIIM MDIO buses backed by regmap-accessible switch registers.

## Important APIs/Data Structures
- `mscc_miim_setup()` takes a device, output `mii_bus`, bus name, regmap, status register offset, and read-error policy.

## Control Flow
A switch or platform driver obtains a regmap, calls `mscc_miim_setup()`, and receives an MDIO bus that performs MIIM operations through the supplied register map. The caller then registers or uses the returned bus according to MDIO core expectations.

## Dependencies
Includes device, PHY, and regmap headers. Depends on `struct mii_bus` and regmap accessors.

## Integration Points
Integrates MSCC switch MIIM hardware with Linux PHY management. The `ignore_read_errors` option lets callers adapt to devices where read failures are expected during probing or status checks.

## Risks
Wrong `status_offset` can make busy/complete polling unreliable. Ignoring read errors may hide genuine bus failures. Regmap locking and MDIO bus locking must compose without deadlocks.

## Test/Build Signals
Build signals include MSCC switch/MIIM users. Runtime validation should cover bus setup, PHY discovery, read/write operations, timeout/error handling, and read-error policy behavior.
