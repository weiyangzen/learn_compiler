# Research: sources/linux/drivers/net/mdio/mdio-cavium.c

## Purpose
Provides shared Cavium/OCTEON/Thunder MDIO bus operations for controllers using the SMI register block described in `mdio-cavium.h`.

## Important APIs/Data Structures
Exports `cavium_mdiobus_read_c22`, `cavium_mdiobus_write_c22`, `cavium_mdiobus_read_c45`, and `cavium_mdiobus_write_c45`. It operates on `struct cavium_mdiobus` and SMI unions for clock, command, read data, and write data registers.

## Control Flow
Each operation ensures the controller is in C22 or C45 mode via `cavium_mdiobus_set_mode`. C45 access first issues an address transaction. Reads and writes program SMI command/data registers, then poll pending bits with bounded delay loops before returning data or `-EIO`.

## Dependencies
Depends on the local `mdio-cavium.h` register layout and accessors, delay primitives, MMIO/CSR access, and `mii_bus` callback conventions.

## Integration Points
Used by wrapper drivers such as `mdio-octeon.c` and Thunder-family drivers selected through `MDIO_CAVIUM`.

## Risks
Mode switching is shared per controller, so callers rely on MDIO core serialization. Poll loops use fixed iteration counts and can return `-EIO` for invalid reads or stuck pending bits. C45 write/read correctness depends on the address phase completing.

## Test/Build Signals
Build under `CONFIG_MDIO_CAVIUM` or selected wrapper configs. Runtime signals include successful C22/C45 PHY access through Octeon/Thunder wrappers and timeout/error behavior when SMI pending or valid bits do not resolve.
