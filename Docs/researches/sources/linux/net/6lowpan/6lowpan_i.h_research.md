# Research: sources/linux/net/6lowpan/6lowpan_i.h

## Purpose

`6lowpan_i.h` is the private internal header for the 6LoWPAN core files in this directory. It provides a link-layer type predicate, declares shared core symbols, and hides debugfs support behind `CONFIG_6LOWPAN_DEBUGFS`.

## Important APIs/Data Structures

- `lowpan_is_ll(dev, lltype)`: returns whether a 6LoWPAN net device uses the requested lowpan link-layer type.
- `lowpan_ndisc_ops`: external neighbor-discovery operations used by registration.
- `addrconf_ifid_802154_6lowpan()`: builds an IPv6 interface identifier from 802.15.4 short address state.
- Debugfs hooks: `lowpan_dev_debugfs_init()`, `lowpan_dev_debugfs_exit()`, `lowpan_debugfs_init()`, and `lowpan_debugfs_exit()`.

## Control Flow

When debugfs is enabled, this header exposes real debugfs functions implemented in `debugfs.c`. When disabled, it supplies inline no-op stubs so callers in `core.c` do not need preprocessor branches around each call.

## Dependencies

The header depends on `linux/netdevice.h` and `net/6lowpan.h` for `struct net_device`, `struct lowpan_dev`, `enum lowpan_lltypes`, and lowpan device accessors.

## Integration Points

`core.c` uses the debugfs hooks and `lowpan_is_ll()`. `debugfs.c` uses `lowpan_is_ll()` when adding IEEE 802.15.4-specific debugfs files. `iphc.c` includes this header for lowpan internals while performing compression/decompression decisions.

## Risks

`lowpan_is_ll()` assumes the caller already verified `dev->type == ARPHRD_6LOWPAN`; using it on a non-lowpan device would interpret private data incorrectly. The no-op debugfs stubs make missing debugfs support silent by design, so tests should not expect debugfs files unless the config is enabled.

## Test/Build Signals

The header's behavior changes with `CONFIG_6LOWPAN_DEBUGFS`. Build signals are successful compilation of `core.c`, `debugfs.c`, and `iphc.c` with both debugfs enabled and disabled. Runtime signals are presence or absence of `/sys/kernel/debug/6lowpan` entries.
