# Research: sources/linux/drivers/s390/cio/chp.h

## Purpose
Defines the channel-path contract shared by the CIO, CSS, CHSC, and ccw-device layers. It gives other files a typed representation of a channel path and helpers for channel-path status, masks, descriptions, configuration, and measurement attributes.

## Important APIs/Data Structures
`struct chp_link` identifies a channel path plus optional full-link-address filtering. `struct channel_path` embeds a Linux `device`, `chp_id`, serialization mutex, logical state, format 0/1/3 path descriptions, and channel measurement metadata. Constants define channel-path configure status and event values such as `CHP_ONLINE`, `CHP_OFFLINE`, `CHP_VARY_ON`, `CHP_VARY_OFF`, and `CHP_FCES_EVENT`. `chp_test_bit()` and `chpid_to_chp()` are inline helpers.

## Control Flow
This header does not execute control flow itself. It exposes call points used by `chp.c` to create/update channel paths, by `chsc.c` to notify path events, and by `device.c` to map a `chp_link` to a subchannel path mask.

## Dependencies
Includes Linux device/mutex/types headers, s390 `chpid` definitions, and local `chsc.h` and `css.h`. The inline `chpid_to_chp()` depends on `css_by_id()` and the `channel_subsystem.chps` array.

## Integration Points
`chp_get_sch_opm()` is used to derive operational path masks for I/O subchannels. `chp_add_cmg_attr()` and `chp_remove_cmg_attr()` are driven by CHSC/CSS measurement enablement. `chp_cfg_schedule()` and `chp_cfg_cancel_deconfigure()` are called by CHSC event processing.

## Risks
The header exposes direct access to `struct channel_path` fields, so callers must respect `channel_path.lock` where descriptions or mutable measurement fields can change. `chpid_to_chp()` hides a single-CSS assumption through `css_by_id()`.

## Test/Build Signals
Build signals are compile-time consistency across `chp.c`, `chsc.c`, `css.c`, and `device.c`. Runtime signals include correct channel-path sysfs naming, path-mask updates from `chp_ssd_get_mask()`, and no NULL dereferences when paths are missing.
