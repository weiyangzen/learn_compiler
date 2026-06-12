# Research: sources/linux/drivers/net/wireguard/generated/netlink.c

## Purpose
This generated file provides WireGuard generic-netlink policy tables and split operation descriptors from the YNL spec. It defines what attributes are accepted for `GET_DEVICE` and `SET_DEVICE`, then maps those commands to implementation callbacks in `netlink.c`.

## Important APIs/Data Structures
- `wireguard_wgallowedip_nl_policy[]` validates allowed-IP nested attributes.
- `wireguard_wgpeer_nl_policy[]` validates peer nested attributes including keys, endpoint, counters, allowed IPs, and protocol version.
- `wireguard_get_device_nl_policy[]` and `wireguard_set_device_nl_policy[]` validate top-level device command attributes.
- `wireguard_nl_ops[2]` declares `WG_CMD_GET_DEVICE` dump callbacks and `WG_CMD_SET_DEVICE` doit callback with admin permissions.

## Control Flow
There is no dynamic control flow beyond generic-netlink dispatch using `wireguard_nl_ops`. Generic netlink validates incoming attributes with these policies, then calls `wg_get_device_start()`, `wg_get_device_dumpit()`, `wg_get_device_done()`, or `wg_set_device_doit()`.

## Dependencies
It depends on netlink/genetlink headers, `uapi/linux/wireguard.h` constants, time type definitions, and local generated declarations in `generated/netlink.h`.

## Integration Points
- `netlink.c` installs `wireguard_nl_ops` in its `genl_family`.
- The operation callbacks are implemented manually in `netlink.c`; this file only supplies generated validation/dispatch metadata.
- The source of truth is `Documentation/netlink/specs/wireguard.yaml`, regenerated through `tools/net/ynl/ynl-regen.sh`.

## Risks
- Manual edits would be overwritten and may diverge from the YNL/UAPI contract.
- Policy masks and exact lengths gate kernel/user ABI compatibility; incorrect masks could reject valid userspace or accept unsupported flags.
- The generated maxattr values must stay in sync with UAPI enum ordering.

## Test/Build Signals
- Compile/link verifies callback names and exported policy symbols.
- Netlink ABI tests or `wg` userspace configuration paths exercise validation, nested peer/allowed-IP parsing, and command permissions.
