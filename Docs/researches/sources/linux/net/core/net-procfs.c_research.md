# Research: sources/linux/net/core/net-procfs.c

## Purpose

`net-procfs.c` creates and implements classic `/proc/net` files for network device statistics, softnet per-CPU state, packet-type registrations, and multicast addresses. It registers these proc entries per network namespace.

## Important APIs/Data Structures

- `dev_seq_ops` backs `/proc/net/dev` using `for_each_netdev_dump()` and `dev_get_stats()`.
- `softnet_seq_ops` backs `/proc/net/softnet_stat` by iterating online CPUs and reading `struct softnet_data`.
- `struct ptype_iter_state` tracks packet-type iteration state and current device for `/proc/net/ptype`.
- `ptype_seq_ops` walks device-specific packet handlers, namespace packet handlers, and global `ptype_base[]` buckets under RCU.
- `dev_mc_seq_ops` backs `/proc/net/dev_mcast` by iterating multicast hardware addresses on each device.
- `dev_proc_ops` and `dev_mc_net_ops` are pernet registrations for creating/removing namespace-local proc entries.
- `dev_proc_init()` registers both pernet subsystems.

## Control Flow

`dev_proc_net_init()` creates `dev`, `softnet_stat`, and `ptype` under a namespace's `proc_net`, then initializes wireless extensions proc support. On any failure it removes entries already created. `dev_proc_net_exit()` removes them in reverse and tears down wireless proc support.

`/proc/net/dev` iteration starts with a header token and then walks devices by ifindex under RCU. `/proc/net/softnet_stat` skips offline CPUs and prints counters plus queue lengths. `/proc/net/ptype` starts with a header, then walks packet handler lists while filtering entries to the reading namespace. `/proc/net/dev_mcast` reuses device iteration and prints multicast address entries while holding the device address lock.

## Dependencies

The file depends on procfs, seq_file, network namespace proc roots, netdevice iteration/stat APIs, `softnet_data`, packet type lists, RCU, wireless extension proc hooks, and internal `dev.h` helpers.

## Integration Points

`dev_proc_init()` is called from networking initialization to publish namespace-aware proc files. User-space tools consume `/proc/net/dev` and `/proc/net/softnet_stat` for interface and packet-processing counters. Packet socket/debug tooling can inspect `/proc/net/ptype`, while multicast state is exposed through `/proc/net/dev_mcast`.

## Risks

The proc files expose legacy text formats, so field ordering and formatting are ABI-like. Iteration relies on RCU and position bookkeeping across changing device and packet-type lists. Softnet output intentionally omits offline CPUs, so readers must use the printed CPU index rather than line number. Error unwind in proc creation must stay complete to avoid partial namespace state.

## Test/Build Signals

Build coverage requires `CONFIG_PROC_FS` users of the networking proc initialization path. Runtime validation includes checking that each network namespace gets `dev`, `softnet_stat`, `ptype`, and `dev_mcast`, that entries disappear on namespace teardown, and that `/proc/net/dev` counters match `dev_get_stats()` behavior.
