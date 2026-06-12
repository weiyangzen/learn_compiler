# Research: sources/linux/drivers/net/can/dev/dev.c

## Purpose
`dev.c` implements generic SocketCAN netdevice lifecycle and state helpers. It allocates CAN netdevices, tracks state changes, handles bus-off restart, validates registration properties, configures MTU/capabilities, supports hardware timestamp ops, and registers CAN rtnetlink support.

## Important APIs/data structures
- Exports `alloc_candev_mqs()`, `free_candev()`, `register_candev()`, `unregister_candev()`, `open_candev()`, `close_candev()`, and `safe_candev_priv()`.
- Exports state helpers `can_get_state_str()`, `can_get_ctrlmode_str()`, `can_state_get_by_berr_counter()`, `can_change_state()`, `can_restart_now()`, and `can_bus_off()`.
- Provides timestamp helpers `can_hwtstamp_get()`, `can_hwtstamp_set()`, and `can_ethtool_op_get_ts_info_hwts()`.
- Uses `struct can_priv`, `struct can_ml_priv`, echo SKB arrays, restart delayed work, and optional termination GPIO state.

## Control flow
Allocation creates a netdevice with CAN setup, lays out driver private data, CAN mid-layer private data, and echo SKB storage. Registration validates timing/termination consistency, obtains optional termination GPIO metadata, assigns rtnetlink ops, marks carrier off, and registers the netdevice. Open validates configured timing and FD data timing; close cancels restart work and flushes echo SKBs. Bus-off disables carrier and optionally schedules restart work that calls the driver `do_set_mode(CAN_MODE_START)`.

## Dependencies
- Depends on CAN netlink registration functions and CAN mid-layer helpers.
- Uses netdevice, workqueue, GPIO, OF, and timestamping APIs.
- Controller drivers depend on this file for common lifecycle behavior.

## Integration points
- CC770, CTU, dummy CAN, and ESDACC all call `alloc_candev()`, `register_candev()`, `open_candev()`, and `close_candev()`.
- Netlink support is registered at module init via `can_netlink_register()`.
- Bus-off flow calls back into each driver's `do_set_mode()`.

## Risks
- `struct can_priv` must be the first member of driver-private structures for all consumers.
- Registration rejects inconsistent capability fields, so drivers must set timing constants and bitrate tables coherently.
- Restart flow assumes bus-off means no in-flight traffic and flushes echo SKBs.
- Termination GPIO defaults to disabled, which is safe but may surprise boards expecting default termination.

## Test/build signals
- Module init logs the CAN device driver interface after netlink registration succeeds.
- Tests should cover netdevice allocation layout, registration validation failures, open without bit timing, FD open with missing data timing, bus-off restart, and echo flush on close.
