# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_impl.c

## Purpose
This file adapts LAN966x hardware VCAP blocks to the shared Microchip VCAP API. It describes the ES0, IS1, and IS2 instances, allocates `vcap_admin` state, initializes hardware table ranges, validates rule keysets against current port parser configuration, transfers rule cache data to registers, exposes debugfs hooks, and tears the control plane down.

## Important APIs/Data Structures
- `lan966x_vcap_inst_cfg[]` is the local instance table: VCAP type, target instance, lookup count, chain-id range, entry count, and ingress/egress direction.
- `struct lan966x_vcap_cmd_cb` carries the device and target instance into `readx_poll_timeout()`.
- `lan966x_vcap_ops` implements `struct vcap_operations`: keyset validation, default key insertion, cache erase/read/write, table init/update/move, and port info.
- `lan966x_vcap_admin_alloc()` builds each `vcap_admin`, including key, mask, and action cache streams sized by `STREAMSIZE`.
- `lan966x_vcap_init()` publishes `struct vcap_control` through `lan966x->vcap_ctrl`.

## Control Flow
Initialization allocates a `vcap_control`, then loops over `lan966x_vcap_inst_cfg[]`. Each instance gets an admin, its table range initialized through `__lan966x_vcap_range_init()`, and per-port key deselection defaults applied. After all admins are linked, debugfs entries are created, IS1/IS2/ES0 are enabled for existing ports, ES0 statistics are configured to use ESDX hits, and the control pointer is stored.

Rule programming flows through the common VCAP API into `lan966x_vcap_ops`. Cache write/read routines translate VCAP API cache arrays to `VCAP_ENTRY_DAT`, `VCAP_MASK_DAT`, `VCAP_ACTION_DAT`, and `VCAP_CNT_DAT` registers, then `lan966x_vcap_update()` or `lan966x_vcap_move()` issues the hardware command and waits for `UPDATE_SHOT` to clear.

## Dependencies
- Internal LAN966x register helpers and state from `lan966x_main.h`.
- Generated LAN966x VCAP metadata from `lan966x_vcap_ag_api.h`.
- Common VCAP core/client/debugfs APIs from `vcap_api.h`, `vcap_api_client.h`, and `vcap_api_debugfs.h`.
- Linux allocation, list, mutex, polling, spinlock, and debugfs infrastructure through included driver headers.

## Integration Points
- Traffic-control flower/goto users feed rules into the shared VCAP API, which calls this file's operations.
- Port netdevices are converted to `struct lan966x_port` with `netdev_priv()` to add default ingress or egress fields.
- ES0 counter handling integrates with system statistics registers under `lan966x->stats_lock`.
- Debugfs is attached under `lan966x->debugfs_root` and per-port debugfs nodes are registered for each active port.

## Risks
- `lan966x_vcap_init()` returns immediately on admin allocation failure without freeing previously allocated admins or the control object, so failure-path cleanup is fragile.
- Keyset validation depends on current parser register settings; stale or unexpected port key-selection values can reject otherwise valid rules.
- ES0 ESDX counter code masks the rule id to 8 bits, so counter aliasing is possible if callers assume wider ids.
- Hardware update polling ignores the timeout result, so a stuck VCAP command is not propagated to callers.
- The cache streams are fixed to `STREAMSIZE`; generated VCAP metadata changes must remain compatible with that size.

## Test/Build Signals
- Build coverage requires `CONFIG_LAN966X_SWITCH` and the common `VCAP` support selected by the driver Kconfig.
- Useful runtime signals are VCAP debugfs dumps, tc flower rule insertion/deletion, counter reads, and rule movement under priority changes.
- Exercise IS1, IS2, and ES0 paths separately because they use different default fields, parser key selection, and counter handling.
