# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_port.h

## Purpose
This header publishes the MCDI port wrapper interface used by NIC-type code and the SFC driver core. It keeps the simple port lifecycle and fault/capability helpers separate from the larger common MCDI port implementation.

## Important APIs/Data Structures
- `efx_mcdi_phy_get_caps(struct efx_nic *efx)` returns firmware-reported PHY capability bits.
- `efx_mcdi_mac_check_fault(struct efx_nic *efx)` reports whether the MAC is faulted.
- `efx_mcdi_port_probe(struct efx_nic *efx)` initializes MCDI PHY state and MAC stats.
- `efx_mcdi_port_remove(struct efx_nic *efx)` releases those resources.

## Control Flow
The header has no runtime control flow. It provides declarations for code that binds a NIC family to the MCDI port implementation.

## Dependencies
It includes `net_driver.h` for `struct efx_nic` and core SFC types. Implementations live in `mcdi_port.c` and call into `mcdi_port_common.c`.

## Integration Points
The declarations are expected to be assigned to `struct efx_nic_type` callbacks such as `probe_port`, `remove_port`, and `check_mac_fault`, or called by neighboring SFC code that needs MCDI PHY capabilities.

## Risks
This header is intentionally thin; the main risk is interface drift if the implementation signature changes without updating NIC-type users. Callers still need to respect lifecycle ordering, especially `efx->phy_data` validity.

## Test/Build Signals
Compilation of SFC NIC-type objects is the primary signal. Runtime coverage comes from successful NIC probe/remove and ethtool or monitor paths that call the exported helpers.
