# Research: sources/linux/net/mac802154/main.c

## Purpose
`main.c` provides mac802154 subsystem setup, hardware allocation/registration APIs for IEEE 802.15.4 drivers, RX tasklet dispatch, PHY timing configuration, and module init/exit.

## Important APIs/Data Structures
- Exported driver APIs: `ieee802154_alloc_hw()`, `ieee802154_free_hw()`, `ieee802154_register_hw()`, `ieee802154_unregister_hw()`, and `ieee802154_configure_durations()`.
- `ieee802154_tasklet_handler()` drains `local->skb_queue` and dispatches `IEEE802154_RX_MSG` packets to `ieee802154_rx()`.
- `struct ieee802154_local` is allocated inside `wpan_phy` private storage, with driver private data aligned after it.

## Control Flow
- Allocation validates required driver ops, creates a `wpan_phy`, lays out local/driver private memory, initializes interface lists, queues, workers, tasklet, completion, and supported default ranges.
- Registration creates workqueues, configures timers and PHY durations, normalizes supported ranges based on hardware flags, registers the PHY, and creates a default `wpan%d` node interface.
- Unregister kills tasklet/workqueues, removes interfaces under RTNL, destroys workqueues, and unregisters the PHY.
- Module init/exit delegates interface registration cleanup and waits for RCU callbacks on exit.

## Dependencies
- Uses kernel module, netdevice, netlink, cfg802154, and mac802154 headers.
- Calls interface helpers such as `ieee802154_iface_init()`, `ieee802154_if_add()`, and `ieee802154_remove_interfaces()`.
- Uses workers implemented in TX, scan, and RX files.

## Integration Points
- Driver modules call the exported allocation/register/free/unregister APIs.
- RX IRQ-safe enqueueing in `rx.c` is consumed by this file’s tasklet.
- Workqueues created here run TX sync work, scan work, beacon work, and MAC command work.

## Risks
- Registration has multi-stage cleanup; leaks or double-destroy risks concentrate around workqueue and PHY registration failures.
- `ieee802154_free_hw()` asserts no interfaces remain.
- PHY duration configuration only covers known pages/channels and silently leaves unknown durations unchanged after debug output.

## Test/Build Signals
- Exported symbols are linker-visible integration points for drivers.
- Module init uses `subsys_initcall`; unload calls `rcu_barrier()`.
- No direct unit tests are included.
