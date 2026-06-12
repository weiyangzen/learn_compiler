# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_port.c

## Purpose
`mcdi_port.c` is the Siena MCDI-backed port probe/remove shim. It wires Linux MDIO callbacks to management-controller commands, exposes a MAC fault query, and composes PHY probing with MAC statistics buffer setup.

## Important APIs/Data Structures
- `efx_mcdi_mdio_read()` and `efx_mcdi_mdio_write()` implement `struct mdio_if_info` callbacks using `MC_CMD_MDIO_READ` and `MC_CMD_MDIO_WRITE`.
- `efx_siena_mcdi_mac_check_fault()` queries `MC_CMD_GET_LINK` and treats command failure as a fault.
- `efx_siena_mcdi_port_probe()` initializes `efx->mdio` callback state, calls `efx_siena_mcdi_phy_probe()`, then allocates MAC stats resources with `efx_siena_mcdi_mac_init_stats()`.
- `efx_siena_mcdi_port_remove()` releases PHY private data and MAC stats resources.
- The central state object is `struct efx_nic`, especially `mdio`, `mdio_bus`, and the PHY/stat fields initialized by `mcdi_port_common.c`.

## Control Flow
Probe first installs Clause 45/Clause 22-emulated MDIO methods, then delegates full PHY discovery and initial link state population to the common MCDI port layer. If PHY probing fails, stats are not initialized. Remove performs the inverse at a high level: PHY data is freed and the stats DMA buffer is released.

MDIO read/write functions build fixed-size MCDI buffers, populate bus/PRTAD/DEVAD/address fields, issue the RPC, validate the firmware status word, and return either the MDIO value or an error.

## Dependencies
- Includes `efx.h`, `mcdi.h`, `mcdi_pcol.h`, `nic.h`, `selftest.h`, and `mcdi_port_common.h`.
- Depends on `efx_siena_mcdi_rpc()` for all firmware communication.
- Depends on common PHY/MAC helpers declared in `mcdi_port_common.h`.
- Uses Linux MDIO callback conventions through `struct mdio_if_info`.

## Integration Points
- The NIC type's `probe_port`, `remove_port`, and `check_mac_fault` hooks can point at these exported functions.
- MDIO callbacks are used by generic MDIO/ethtool PHY operations after probe.
- MAC stats allocation here is consumed later by stats start/pull/stop paths in `mcdi_port_common.c`.

## Risks
- `efx_siena_mcdi_mac_check_fault()` returns true on any MCDI error, which is conservative but can conflate transient management-controller failures with real MAC faults.
- MDIO status values other than `MC_CMD_MDIO_STATUS_GOOD` are collapsed to `-EIO`, losing detailed firmware cause.
- Probe ordering matters: consumers of `efx->mdio` assume callbacks and bus fields are valid after this routine succeeds.

## Test/Build Signals
- Compile-time `BUILD_BUG_ON()` checks verify expected zero-length `MC_CMD_GET_LINK` input.
- Functional signals include successful port probe, working ethtool/MDIO accesses, MAC stats buffer allocation, and clean unload without leaked PHY data or stats DMA memory.
