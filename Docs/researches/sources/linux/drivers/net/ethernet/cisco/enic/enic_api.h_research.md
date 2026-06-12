# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_api.h

## Purpose
This header declares the external enic API for proxying vNIC device commands by VF index.

## Important APIs/data structures
The only exported prototype is `enic_api_devcmd_proxy_by_index`, taking a netdev, VF index, vNIC device command enum, two argument pointers, and a wait value.

## Control flow
The header does not execute control flow. It lets external or cross-file users call the implementation in `enic_api.c`.

## Dependencies
It includes `vnic_dev.h` for `enum vnic_devcmd_cmd` and forward-declares use of `struct net_device` through included dependencies.

## Integration points
This header is the compile-time contract for callers of the enic device-command proxy API. The implementation uses `enic.h` state and vNIC command helpers.

## Risks
Prototype changes must be synchronized with all callers and `enic_api.c`. Because the API exposes low-level command arguments by pointer, type and lifetime expectations must remain clear to callers.

## Test/build signals
Build signals are no prototype mismatch warnings and successful linkage of callers to `enic_api_devcmd_proxy_by_index`. Runtime behavior is covered by the implementation report.
