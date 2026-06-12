# Research: sources/linux/drivers/net/wireless/ti/wlcore/sysfs.c

## Purpose

`sysfs.c` exposes wlcore runtime attributes through sysfs: Bluetooth coexistence state control, hardware PG version reporting, and a binary firmware log reader backed by the driver's in-memory firmware log buffer.

## Important APIs and Data Structures

- `wlcore_sysfs_init(struct wl1271 *wl)` creates sysfs files.
- `wlcore_sysfs_free(struct wl1271 *wl)` removes sysfs files.
- `bt_coex_state` is a read/write device attribute backed by `wl->sg_enabled` and `wl1271_acx_sg_enable()`.
- `hw_pg_ver` is a read-only device attribute backed by `wl->hw_pg_ver`.
- `fwlog_attr` is a read-only binary attribute backed by `wl->fwlog` and `wl->fwlog_size`.

## Control Flow

- `bt_coex_state_show()` locks `wl->mutex` and emits the current soft-gemini/coexistence state plus accepted values.
- `bt_coex_state_store()` parses an unsigned integer, normalizes it to boolean, updates `wl->sg_enabled`, and if the device is on, wakes it with runtime PM, sends `wl1271_acx_sg_enable()`, and autosuspends.
- `hw_pg_ver_show()` emits the hardware PG version or `n/a` when unknown.
- `wl1271_sysfs_read_fwlog()` takes `wl->mutex` interruptibly, returns EOF if the log is invalidated, copies up to the requested count from the firmware log buffer, decrements `fwlog_size`, and compacts unread data with `memmove()`.
- Init creates `bt_coex_state`, `hw_pg_ver`, then `fwlog`; failure unwinds previously created attributes. Free removes all three in reverse-like order.

## Dependencies

- Runtime PM for safe firmware command access in the coexistence setter.
- ACX command helper `wl1271_acx_sg_enable()`.
- Linux sysfs/device APIs: `device_create_file`, `device_create_bin_file`, `sysfs_emit`, and removal counterparts.
- Shared driver fields from `struct wl1271`, especially `mutex`, `state`, `dev`, `sg_enabled`, `hw_pg_ver`, `fwlog`, and `fwlog_size`.

## Integration Points

- `main.c` calls `wlcore_sysfs_init()` after successful mac80211 registration and `wlcore_sysfs_free()` during hardware free.
- `rx.c` and `main.c` feed the firmware log buffer through logger packet handling and panic-log reading.
- User space reads these attributes under the wlcore device node for diagnostics and coexistence control.

## Risks

- `bt_coex_state_store()` returns `count` even on parse errors and ignores the return from `wl1271_acx_sg_enable()`, which can hide failed writes from user space.
- Firmware log reads disregard `pos` and destructively consume the in-memory buffer; concurrent readers get split/truncated data.
- `fwlog_size < 0` is used as an invalidation signal during free, so all producers and readers must hold `wl->mutex` consistently.
- Init failure ordering must match created files to avoid leaked sysfs entries.

## Test and Build Signals

- Build signals require sysfs binary attribute APIs and `sysfs_emit()` availability.
- Runtime signals include presence of `bt_coex_state`, `hw_pg_ver`, and `fwlog` after driver load, successful coexistence toggles when firmware is on, `n/a` before PG version is known, and nonblocking EOF from `fwlog` after driver removal.
