# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_api.c

## Purpose
This file exposes a small external API for issuing a vNIC device command proxy by VF index through a netdev.

## Important APIs/data structures
The key function is `enic_api_devcmd_proxy_by_index(struct net_device *netdev, int vf, enum vnic_devcmd_cmd cmd, u64 *a0, u64 *a1, int wait)`. It obtains `struct enic` via `netdev_priv`, validates the VF with `enic_is_valid_vf`, serializes API access with `enic_api_lock`, checks `enic_api_busy`, and invokes `vnic_dev_cmd_proxy_by_index`.

## Control flow
The function rejects invalid VF indexes with `-EINVAL`. It then locks `enic_api_lock`, returns `-EBUSY` if another API operation is marked busy, otherwise forwards the command to firmware/vNIC command proxying and unlocks before returning the result.

## Dependencies
It depends on `enic.h` for private state and VF validation, `vnic_dev.h` for command definitions, and Linux netdevice/spinlock semantics. It also relies on `enic_main.c` maintaining `enic_api_busy` around sensitive reset/open/close windows.

## Integration points
The declaration is in `enic_api.h`. This API is a driver-level bridge for callers that need to proxy device commands to VFs through a PF netdev.

## Risks
Correctness depends on all reset and lifecycle paths marking `enic_api_busy` consistently. This function validates only the VF index and busy flag; command-specific validation is left to lower vNIC device-command logic. Locking is a plain spin lock, so callers must not require sleeping while holding it beyond this wrapper's scope.

## Test/build signals
Build signals are successful linkage with `enic_api.h` and `vnic_dev_cmd_proxy_by_index`. Runtime signals include `-EINVAL` for out-of-range VFs, `-EBUSY` during protected lifecycle operations, and successful firmware command status for valid calls.
