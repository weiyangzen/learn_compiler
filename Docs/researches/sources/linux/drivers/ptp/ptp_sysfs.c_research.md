# Research: sources/linux/drivers/ptp/ptp_sysfs.c

## Purpose

This file implements the generic sysfs interface for PTP clocks. It exposes clock capabilities, controls for external timestamp/PEROUT/PPS features, virtual clock management, and per-pin function assignment.

## Important APIs/Data Structures

- `ptp_attrs` and `ptp_group` define the standard PTP device attributes.
- `ptp_groups` is the exported attribute-group list used during PTP device registration.
- Macros such as `PTP_SHOW_INT()` generate read-only capability attributes from `struct ptp_clock_info`.
- `n_vclocks` and `max_vclocks` attributes manage virtual clocks through `ptp_vclock_register()` and `ptp_vclock_unregister()`.
- `ptp_populate_pin_groups()` and `ptp_cleanup_pin_groups()` allocate and free the dynamic `pins/` attribute group based on `info->pin_config`.

## Control Flow

- Static attributes expose clock name and capability counts such as max adjustment, alarms, external timestamp channels, periodic outputs, pins, and PPS availability.
- `extts_enable_store()` parses an external timestamp index and enable flag, validates against `n_ext_ts`, and calls the driver's `enable()` callback.
- `fifo_show()` dequeues one event from the first timestamp event queue and prints index, seconds, and nanoseconds.
- `period_store()` parses PEROUT start and period values and enables or disables the driver's periodic output based on whether period is nonzero.
- `pps_enable_store()` requires `CAP_SYS_TIME`, parses a boolean, and calls the driver's PPS enable operation.
- `n_vclocks_store()` grows or shrinks virtual clocks under `n_vclocks_mux`, updates stored indices, and emits free-running behavior messages for physical clocks without cycle support.
- `max_vclocks_store()` reallocates the virtual clock index array when the new maximum is valid and not below current usage.
- Pin show/store callbacks map attribute names to pin indices and call `ptp_set_pinfunc()` under `pincfg_mux`.

## Dependencies

- PTP internal structures and helpers from `ptp_private.h`.
- Driver-provided `struct ptp_clock_info` fields and callbacks.
- Sysfs, capability checks, dynamic allocation, device model, and list helpers.
- Virtual clock implementation in `ptp_vclock.c` and pin validation/configuration in the PTP chardev/core path.

## Integration Points

- Every registered PTP device uses `ptp_groups` for its generic sysfs attributes.
- Userspace writes to sysfs as an alternative to PTP ioctls for simple event/PEROUT/PPS operations.
- Virtual clock management is exposed through physical PTP devices and hidden on virtual PTP devices.
- Dynamic pin attributes appear under `pins/` with names provided by the driver's `pin_config`.

## Risks

- `fifo_show()` always uses the first timestamp event queue, so sysfs FIFO reads are not equivalent to all open chardev queues.
- Sysfs parsing uses space-separated integer fields; malformed or out-of-range requests return `-EINVAL` or driver callback errors.
- Virtual clock shrink uses reverse child iteration and a count value where `-EINVAL` is used as a non-error break condition.
- `max_vclocks_store()` allocates an `unsigned int *` but stores into `ptp->vclock_index`, which is an `int *`; size equivalence is assumed.
- PPS enable is gated by `CAP_SYS_TIME`, but EXTS and PEROUT sysfs paths rely on driver validation and sysfs permissions.

## Test/Build Signals

- Build signal: this file must link with PTP core, chardev pin helpers, and virtual clock helpers.
- Sysfs signal: attributes should appear or disappear according to `ptp_is_attribute_visible()` and each clock's capabilities.
- Event signal: enabling EXTS/PEROUT/PPS through sysfs should call the underlying driver's `enable()` callback.
- Virtual-clock signal: writing `n_vclocks` should create/remove child PTP devices and update `n_vclocks` output.
- Pin signal: drivers with programmable pins should get a `pins/` group whose attributes reflect and update pin function/channel state.
