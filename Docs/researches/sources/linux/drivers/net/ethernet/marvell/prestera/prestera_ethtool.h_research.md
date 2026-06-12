# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_ethtool.h

## Purpose

This header publishes the Prestera ethtool operations table to netdev setup code. It intentionally exposes only `prestera_ethtool_ops` plus forward declarations for Prestera port/event types.

## Important APIs and Data Structures

- `extern const struct ethtool_ops prestera_ethtool_ops` is the single exported symbol from the ethtool implementation.
- `struct prestera_port_event` and `struct prestera_port` are forward declared so consumers do not need full Prestera structure definitions from this header alone.

## Control Flow

During port creation, the main driver assigns `dev->ethtool_ops` to `&prestera_ethtool_ops`. After registration, kernel ethtool dispatch invokes the callbacks implemented in `prestera_ethtool.c`.

## Dependencies

The header includes `<linux/ethtool.h>` for `struct ethtool_ops`. It does not include the core Prestera header, which keeps dependencies minimal for code that only needs to attach ethtool operations.

## Integration Points

- Used by `prestera_main.c` when initializing each netdev.
- Backed by the link, FEC, driver-info, stats, and autoneg operations in `prestera_ethtool.c`.

## Risks

- Since this header exposes only the ops table, all helper functions in the implementation remain private. That is good for encapsulation but means any new ethtool helper needed elsewhere requires an explicit new declaration.
- Consumers must ensure the implementation object is linked into the same module or build target, otherwise `prestera_ethtool_ops` will be unresolved.

## Test and Build Signals

- Build signal is successful assignment of `prestera_ethtool_ops` in the netdev creation path.
- Runtime signal is that ethtool commands on a Prestera netdev dispatch to Prestera-specific callbacks rather than generic defaults.
