# Research: sources/linux/drivers/mux/core.c

## Purpose
This file implements the generic Linux multiplexer framework: provider registration, consumer lookup through device tree phandles, state selection/deselection locking, managed resource helpers, and exported mux control/state APIs.

## Important APIs/Data Structures
- `struct mux_chip` and `struct mux_control` are provider objects allocated by `mux_chip_alloc()`/`devm_mux_chip_alloc()`.
- `struct mux_state` pairs a mux control with a consumer-specific requested state.
- `mux_control_select_delay()`, `mux_control_try_select_delay()`, `mux_control_deselect()`, and state variants form the consumer runtime API.
- `mux_control_get()`, `mux_control_get_optional()`, `devm_mux_control_get()`, and mux-state helpers resolve firmware phandles.
- `mux_class`, `mux_type`, and `mux_ida` back device-model registration and lifetime.

## Control Flow
Subsystem init registers a `mux` class and initializes the ID allocator. Providers allocate a chip, fill operations/state metadata, then register it; registration applies configured idle states before `device_add()`. Consumers parse `mux-controls` or `mux-states`, find the provider by OF node, acquire a device reference, and later select/deselect states. Selection locks a semaphore, validates/caches state, invokes the provider `.set`, waits optional settling time, and unlocks only on deselect or failure.

## Dependencies
The core depends on the Linux device model, OF phandle parsing, IDA allocation, semaphores, devres, ktime/fsleep delay helpers, and public mux consumer/driver headers.

## Integration Points
All concrete mux drivers in this group call the provider allocation/register APIs and provide `struct mux_control_ops`. Downstream consumers use this file's exported symbols to obtain mux controls or named mux states from firmware.

## Risks
Correct locking requires every successful select to be paired with a deselect. Provider `.set` failures invalidate the cached state and may trigger an idle-state rollback, so drivers must tolerate repeated or recovery writes. Device-tree cell counts must match the provider's controller count; otherwise consumers receive `-EINVAL` or `-EPROBE_DEFER`.

## Test/Build Signals
Build/link coverage should confirm all `EXPORT_SYMBOL_GPL` references resolve when mux providers/consumers are modular. Runtime signals include class device creation (`muxchipN`), OF lookup deferrals before provider registration, and warning paths for invalid selected states.
