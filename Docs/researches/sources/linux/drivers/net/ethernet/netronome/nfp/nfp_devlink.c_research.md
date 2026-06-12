# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_devlink.c

## Purpose
This file implements NFP devlink operations for shared buffers, e-switch mode, firmware/hardware version reporting, flash update, and physical port split/unsplit registration.

## Important APIs and Data Structures
- `nfp_devlink_ops` exposes `.sb_pool_get`, `.sb_pool_set`, `.eswitch_mode_get`, `.eswitch_mode_set`, `.info_get`, and `.flash_update`.
- `nfp_devlink_port_register()` and `nfp_devlink_port_unregister()` manage devlink physical ports and split attributes.
- Version mapping tables translate NFP hwinfo and NSP version IDs into devlink info keys.
- Port split helpers operate on `struct nfp_eth_table_port` copies derived from `struct nfp_port`.

## Control Flow
Port split/unsplit obtains current ETH port data under RTNL, validates split state/count, handles special 100G CXP lane conversions, applies lane changes through NSP ETH config, commits them, and refreshes the port table. Devlink info fetch builds a serial number from hwinfo, opens NSP, reads running and stored version blocks if available, then appends fixed board hwinfo versions. Flash update delegates to common NSP flash writing.

## Dependencies
It depends on devlink, rtnl, NFP core/NSP/hwinfo APIs, `nfp_app.h`, `nfp_main.h`, and `nfp_port.h`.

## Integration Points
`nfp_main.c` allocates devlink with `nfp_devlink_ops`. App-specific e-switch callbacks are reached through `nfp_app_eswitch_mode_get/set()`. Shared-buffer callbacks use helpers declared in `nfp_main.h`. Port registration is called by port/vNIC setup code outside this subset.

## Risks
Port split changes are hardware-management operations and can fail midway if NSP access or commit fails. Version reporting allocates temporary buffers and must close NSP on all paths. Serial construction concatenates vendor/part/serial without separators by design.

## Test and Build Signals
Runtime signals include `devlink dev info`, `devlink port split/unsplit`, e-switch mode get/set for apps that support it, shared-buffer pool operations, and devlink flash update error reporting through extack.
