# Research: sources/linux/drivers/counter/rz-mtu3-cnt.c

## Purpose
This driver exposes Renesas RZ/G2L MTU3a phase-counting hardware as a generic Counter device. It supports two independent 16-bit counters or one cascaded 32-bit counter, multiple quadrature/pulse-direction modes, per-count enable and ceiling controls, and device-wide selection of cascade and external input source.

## Important APIs/Data Structures
- `struct rz_mtu3_cnt` stores the shared clock, a mutex, pointers to MTU channels, enabled-state flags, and cached 16-bit/32-bit ceiling values.
- Helper routines such as `rz_mtu3_get_hw_ch()`, `rz_mtu3_is_counter_invalid()`, and the `lock_if_*` functions centralize mode and ownership validation.
- Per-count extensions are `direction`, `enable`, and `ceiling`; device extensions are `cascade_counts_enable` and `external_input_phase_clock_select`.
- `rz_mtu3_count_function_read_helper()` maps hardware phase-counting modes to generic Counter functions.

## Control Flow
- `rz_mtu3_cnt_probe()` obtains parent MTU data, enables the shared clock and runtime PM, initializes cached ceilings, points the Counter device at three logical counts and four logical signals, and registers with `devm_counter_add()`.
- Enabling a count goes through `rz_mtu3_count_enable_write()`, which acquires the mutex, optionally takes runtime PM, requests the required hardware channels, programs either 16-bit or cascaded 32-bit defaults, and marks the logical count enabled.
- Reads and writes of count, function, direction, and ceiling all first validate that the requested logical counter matches the current cascade mode and is not blocked by another consumer of the shared channels.
- Device-level bool/enum extensions manipulate shared `TMDR3` bits under locking.
- Runtime PM suspend/resume simply disables or enables the clock.

## Dependencies
- Depends on the parent MTU3 MFD driver and helper APIs from `<linux/mfd/rz-mtu3.h>`.
- Uses runtime PM and the generic Counter subsystem.
- No event/watch path is implemented in this file.

## Integration Points
- Presents three logical counts over two hardware channels, so the generic Counter metadata is used to virtualize one hardware block into multiple user-visible counting configurations.
- Device extensions become top-level sysfs attributes, while per-count extensions appear under each count group.
- The driver relies on the parent device's `struct rz_mtu3` and channel ownership API for safe coexistence with other MTU users.

## Risks
- Logical validity depends on cascade mode; requesting the wrong logical count for the current `TMDR3_LWA` setting returns `-EBUSY`, which can be surprising to userspace.
- Two phase-counting hardware modes are noted as TODO and currently return `-EINVAL`, so the generic Counter function set is intentionally incomplete.
- Channel-sharing semantics are complex: the driver must reject requests when channels are busy but not enabled through this logical device.

## Test/Build Signals
- Built as a platform driver named `rz-mtu3-counter` with runtime PM ops.
- Runtime success signals include one device-level cascade control, one device-level clock-source enum, and three logical counts whose availability changes consistently with cascade mode.
- No explicit selftests are present; correctness depends on coordinated use with the parent MTU3 framework.
