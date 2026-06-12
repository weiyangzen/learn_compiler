# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_port_common.h

## Purpose
`mcdi_port_common.h` defines the public interface for common MCDI port support. It exposes the PHY private-data shape and the PHY/MAC/link/stat functions implemented in `mcdi_port_common.c`.

## Important APIs/Data Structures
- `struct efx_mcdi_phy_data` captures firmware-provided PHY metadata and mutable forced-link capability state.
- Link and PHY functions cover advertising, polling, probe/remove, ethtool link settings, FEC settings, PHY liveness, port reconfiguration, PHY tests, and PHY test names.
- Module functions expose module EEPROM and module-info access.
- MAC functions expose MAC programming and MAC stats DMA buffer lifecycle.

## Control Flow
This header has no executable logic, but it defines the call graph surface used by port probe, ethtool handlers, reset/reconfigure paths, stats paths, and self-test code. The expected lifecycle is PHY probe, repeated poll/reconfigure/query operations, then PHY remove; MAC stats are initialized and finalized around the same port lifetime.

## Dependencies
- Includes `net_driver.h`, `mcdi.h`, and `mcdi_pcol.h`.
- The interface depends on Linux ethtool structures and driver-private `struct efx_nic`.

## Integration Points
- `mcdi_port.c` consumes the probe/remove and MAC stats declarations.
- NIC type operations and ethtool handlers use the exported PHY/MAC routines.
- The PHY data pointer is stored in `efx->phy_data`, so this header defines the expected contents for code that casts that pointer.

## Risks
- The header exposes `struct efx_mcdi_phy_data`; changes to its layout must remain synchronized with MCDI parsing in `mcdi_port_common.c`.
- Callers must hold required locks where implementation expects them, such as `mac_lock` for polling and port changes.
- Incorrect lifecycle pairing can leave `efx->phy_data` dangling or stats buffers unfreed.

## Test/Build Signals
- Build success validates prototypes against implementation and call sites.
- Ettool link, FEC, module EEPROM, self-test, and MAC stats commands exercise most declarations indirectly.
