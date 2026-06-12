# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_port.c

## Purpose
This file is the small PHY/MAC port wrapper for MCDI-backed SFC devices. It exposes the port probe/remove hooks and a couple of direct helpers used by the driver core to query PHY capabilities and MAC fault state.

## Important APIs/Data Structures
- `efx_mcdi_phy_get_caps()` returns `supported_cap` from `struct efx_mcdi_phy_data` stored in `efx->phy_data`.
- `efx_mcdi_mac_check_fault()` sends `MC_CMD_GET_LINK` and treats RPC failure or non-zero `GET_LINK_OUT_MAC_FAULT` as a MAC fault.
- `efx_mcdi_port_probe()` chains `efx_mcdi_phy_probe()` and `efx_mcdi_mac_init_stats()`.
- `efx_mcdi_port_remove()` tears down PHY data and MAC stats through common helpers.

## Control Flow
Port probing first discovers PHY configuration and initial link state through `efx_mcdi_phy_probe()`. If that succeeds, it allocates the DMA statistics buffer with `efx_mcdi_mac_init_stats()`. Removal is the reverse logical cleanup: free PHY data and then free the stats buffer. Fault checking is a synchronous MCDI link query with conservative failure handling.

## Dependencies
The file includes the SFC core NIC definitions, MCDI transport, protocol constants, self-test declarations, and `mcdi_port_common.h`. It relies on `efx->phy_data` being populated by the common PHY probe before capability reads.

## Integration Points
These functions are used as NIC-type port callbacks for devices whose port management is firmware-mediated. They connect `struct efx_nic_type` probe/remove/check-fault hooks to the detailed implementation in `mcdi_port_common.c`.

## Risks
`efx_mcdi_phy_get_caps()` assumes `efx->phy_data` is valid. `efx_mcdi_mac_check_fault()` returns true on any MCDI failure, which is safe for link health but can conflate transport errors with real MAC faults. Probe cleanup depends on higher-level caller behavior if stats initialization fails after PHY data has been allocated.

## Test/Build Signals
Useful checks include building the SFC driver with MCDI support, probing a supported NIC, confirming `MC_CMD_GET_LINK` fault reporting, and verifying port probe failure paths for PHY discovery and stats allocation. Ettool link-capability output indirectly tests `efx_mcdi_phy_get_caps()` data population.
