# Research: sources/linux/net/ieee802154/rdev-ops.h

## Purpose

`rdev-ops.h` provides inline wrappers around `cfg802154_ops` driver callbacks. The wrappers standardize tracing, return-value reporting, optional-operation handling, and argument conversion for PHY/interface configuration, scanning, beaconing, association, and optional experimental LLSEC operations.

## Important APIs and Data Structures

- Interface wrappers include `rdev_add_virtual_intf_deprecated()`, `rdev_del_virtual_intf_deprecated()`, `rdev_add_virtual_intf()`, and `rdev_del_virtual_intf()`.
- Power/lifecycle wrappers are `rdev_suspend()` and `rdev_resume()`.
- PHY/MAC configuration wrappers include `rdev_set_channel()`, `rdev_set_cca_mode()`, `rdev_set_cca_ed_level()`, `rdev_set_tx_power()`, `rdev_set_pan_id()`, `rdev_set_short_addr()`, `rdev_set_backoff_exponent()`, `rdev_set_max_csma_backoffs()`, `rdev_set_max_frame_retries()`, `rdev_set_lbt_mode()`, and `rdev_set_ackreq_default()`.
- Operation wrappers include `rdev_trigger_scan()`, `rdev_abort_scan()`, `rdev_send_beacons()`, `rdev_stop_beacons()`, `rdev_associate()`, and `rdev_disassociate()`.
- Experimental LLSEC wrappers are compiled under `CONFIG_IEEE802154_NL802154_EXPERIMENTAL`.

## Control Flow

Most wrappers emit a trace event, invoke the corresponding `rdev->ops` callback with `&rdev->wpan_phy` and supplied arguments, emit a trace return event, and return the callback result. Optional operations check for a null callback and return `-EOPNOTSUPP`. Experimental LLSEC wrappers directly call LLSEC callbacks without the same trace wrapper pattern.

## Dependencies

The header depends on cfg802154 public operation definitions, the private registered-device layout from `core.h`, and tracepoint declarations from `trace.h`.

## Integration Points

`nl802154.c` uses these wrappers for user-requested configuration and management operations. `nl-phy.c` uses deprecated virtual-interface wrappers for the older netlink family. Drivers implement `cfg802154_ops`; this header is the local call boundary between cfg802154 core/netlink code and driver callbacks.

## Risks

Wrappers that do not check callback presence assume mandatory driver operations; callers must only invoke them when the operation is required. Optional wrappers must keep `-EOPNOTSUPP` behavior stable for userspace. Trace arguments must match callback arguments to keep diagnostics meaningful. The source contains a duplicated `trace_802154_rdev_trigger_scan()` call in `rdev_trigger_scan()`, which may duplicate trace output.

## Test and Build Signals

Build signals include all wrappers compiling against `struct cfg802154_ops` for experimental LLSEC enabled and disabled. Runtime signals include trace events bracketing driver operations, correct `-EOPNOTSUPP` for unsupported optional scan/beacon/association callbacks, administrative nl802154 commands reaching driver callbacks, and no NULL callback dereferences for mandatory-operation assumptions.
