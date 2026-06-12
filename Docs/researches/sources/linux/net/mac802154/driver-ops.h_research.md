# Research: sources/linux/net/mac802154/driver-ops.h

## Purpose

`driver-ops.h` provides inline wrappers around mac802154 driver callbacks. The wrappers centralize optional-operation checks, tracing, sleeping assertions, hardware address-filter setup, filtering-mode setup, and state updates around `struct ieee802154_ops`.

## Important APIs and Data Structures

- TX wrappers: `drv_xmit_async()` and `drv_xmit_sync()`.
- Address/filter wrappers: `drv_set_pan_id()`, `drv_set_extended_addr()`, `drv_set_short_addr()`, `drv_set_pan_coord()`, and `drv_set_promiscuous_mode()`.
- Lifecycle wrappers: `drv_start()` and `drv_stop()`.
- PHY/MAC parameter wrappers: `drv_set_channel()`, `drv_set_tx_power()`, `drv_set_cca_mode()`, `drv_set_lbt_mode()`, `drv_set_cca_ed_level()`, `drv_set_csma_params()`, and `drv_set_max_frame_retries()`.
- Important state includes `struct ieee802154_local`, `struct ieee802154_hw_addr_filt`, `local->hw.flags`, `local->phy->filtering`, and `local->started`.

## Control Flow

Wrappers that may sleep call `might_sleep()`, validate optional driver operations, emit trace events before and after callbacks, and return driver errors. `drv_start()` first programs address filters when hardware advertises filtering support, configures promiscuous mode or frame-field filtering based on requested filtering level, updates the PHY filtering cache, marks the local device started with a memory barrier, and invokes the driver's `start()` callback. `drv_stop()` calls the driver's stop callback, synchronizes tasklet execution, and clears `started`.

## Dependencies

The header depends on Linux types, RTNL definitions, public mac802154 driver structures, internal `ieee802154_i.h`, and trace hooks from `trace.h`.

## Integration Points

`cfg.c`, `iface.c`, suspend/resume paths, and MAC management code use these wrappers instead of calling `local->ops` directly. Driver implementations supply the underlying callbacks through `struct ieee802154_ops`.

## Risks

Optional callback checks return `-EOPNOTSUPP`; callers must handle that when hardware flags imply support. Filtering-level fallback currently maps several requested levels to hardware filtering none plus software filtering, so receive-path filtering must remain consistent. `drv_start()` sets `local->started` before the actual `start()` return, so errors must be considered carefully by callers. The listed source shows `local->ops->stop()` called twice in `drv_stop()`, which is a high-risk snapshot anomaly because stop callbacks are generally not expected to be idempotent.

## Test and Build Signals

Build signals include successful inclusion wherever driver wrappers are used and tracepoint prototype consistency. Runtime signals include trace pairs around driver calls, correct `-EOPNOTSUPP` behavior for absent optional operations, successful start/stop transitions for each filtering level, correct hardware address filter programming, and no tasklet activity after stop.
