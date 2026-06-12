# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_port_common.h

## Purpose
This header defines the shared interface for MCDI-managed port operations. It exposes PHY data storage and the functions used by SFC NIC families, ethtool paths, link monitoring, self-tests, module EEPROM access, and MAC statistics.

## Important APIs/Data Structures
- `struct efx_mcdi_phy_data` stores firmware PHY metadata: flags, type, supported and forced capability masks, channel, port, stats mask, media, MMD mask, and name/revision strings.
- Link helpers convert between MCDI and ethtool capability spaces and decode MCDI link state into `struct efx_link_state`.
- PHY APIs cover probe/remove, poll, link settings, FEC settings, flow-control validation, BIST tests, and module info/EEPROM reads.
- MAC APIs cover MAC programming, MTU-only programming, stats buffer lifecycle, port-number lookup, and link-change event processing.

## Control Flow
The header has no direct runtime flow. Its declarations form the expected call graph: probe fills `efx->phy_data`, get/set operations use that cached state plus fresh MCDI reads, port reconfigure pushes desired state, and remove/fini functions release allocated state and DMA buffers.

## Dependencies
It includes `net_driver.h`, `mcdi.h`, and `mcdi_pcol.h` for SFC core types, MCDI RPC buffer macros, and firmware command/field definitions. The implementations depend on ethtool and netdev structures through declarations.

## Integration Points
This header is included by `mcdi_port.c` and by SFC code that wires ethtool operations or NIC-type callbacks to MCDI-backed implementations. It is also the boundary between firmware protocol constants and the rest of the driver’s Linux-facing port model.

## Risks
The header exposes many functions that assume the port has been probed and `efx->phy_data` is valid. Any mismatch between declarations and MCDI protocol structure sizes will surface at build time or as runtime `-EIO` checks in the implementation. Consumers must respect locking expectations, especially around MAC/link state changes.

## Test/Build Signals
Successful compilation with `mcdi_port_common.c` is the first signal. Runtime tests should exercise ethtool link/FEC/module operations, link polling/event paths, MAC stats lifecycle, and port remove after partial probe failures.
