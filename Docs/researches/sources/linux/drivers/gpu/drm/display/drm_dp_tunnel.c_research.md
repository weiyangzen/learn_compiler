# Research: sources/linux/drivers/gpu/drm/display/drm_dp_tunnel.c

## Purpose
This file implements DRM helpers for DisplayPort tunneling over USB4/Thunderbolt-style links. It detects DP tunnel capability through tunneling DPCD registers, groups tunnels by driver/group ID, manages tunnel object lifetime, enables and disables bandwidth allocation mode, submits bandwidth requests, handles tunnel IRQ/status changes, exposes DPRX/link bandwidth queries, and provides DRM atomic helpers for per-stream tunnel bandwidth validation. The code treats tunnel management as a DRM private-object resource problem where all tunnels in a group share one available-bandwidth budget.

## Important APIs/Data Structures
- `struct drm_dp_tunnel_regs` is a compact buffer holding selected tunneling DPCD registers read in contiguous ranges. The `dptun_info_regs` bitmap and `tunnel_reg_ptr()` mapping avoid reading unrelated registers with possible side effects.
- `struct drm_dp_tunnel` represents one DP tunnel and stores its group, AUX channel, name, kref/debug tracker, bandwidth granularity, estimated/allocated bandwidth, DPRX max rate/lane count, adapter ID, allocation support/enabled state, IO error state, and destroyed state.
- `struct drm_dp_tunnel_group` groups tunnels sharing a nonzero USB4 driver/group ID, owns a DRM private object, and tracks estimated group-wide available bandwidth.
- `struct drm_dp_tunnel_mgr` owns all groups for a DRM device and the waitqueue used for bandwidth request completion.
- `struct drm_dp_tunnel_group_state` and `struct drm_dp_tunnel_state` are the atomic state containers. A tunnel state owns a tunnel reference, a stream ID mask, and a compact bandwidth array indexed by set bits in that mask.
- Exported object/lifetime APIs include `drm_dp_tunnel_mgr_create()`, `drm_dp_tunnel_mgr_destroy()`, `drm_dp_tunnel_detect()`, `drm_dp_tunnel_destroy()`, `drm_dp_tunnel_get()`, `drm_dp_tunnel_put()`, `drm_dp_tunnel_name()`, and `drm_dp_tunnel_set_io_error()`.
- Exported bandwidth/status APIs include `drm_dp_tunnel_enable_bw_alloc()`, `drm_dp_tunnel_disable_bw_alloc()`, `drm_dp_tunnel_bw_alloc_is_enabled()`, `drm_dp_tunnel_alloc_bw()`, `drm_dp_tunnel_get_allocated_bw()`, `drm_dp_tunnel_update_state()`, `drm_dp_tunnel_handle_irq()`, `drm_dp_tunnel_max_dprx_rate()`, `drm_dp_tunnel_max_dprx_lane_count()`, and `drm_dp_tunnel_available_bw()`.
- Atomic APIs include `drm_dp_tunnel_atomic_get_state()`, old/new state getters, `drm_dp_tunnel_atomic_set_stream_bw()`, `drm_dp_tunnel_atomic_get_required_bw()`, `drm_dp_tunnel_atomic_get_group_streams_in_state()`, and `drm_dp_tunnel_atomic_check_stream_bws()`.

## Control Flow
`drm_dp_tunnel_mgr_create()` allocates a manager, initializes a fixed number of groups as DRM private objects, and prepares the bandwidth request waitqueue. `drm_dp_tunnel_detect()` reads a filtered set of tunneling DPCD registers, checks `DP_TUNNELING_SUPPORT`, validates register consistency, creates a tunnel object, assigns it to a group, and records initial bandwidth allocation state.

Bandwidth allocation mode is enabled by `drm_dp_tunnel_enable_bw_alloc()`: it checks the tunnel state, verifies support and nonzero group ID, writes the allocation-mode control register with IRQ unmasking, rereads registers with allocation changes allowed, caches DPRX caps if needed, and initializes group available bandwidth. Disabling allocation mode clears the software allocation to an undetermined `-1` state and writes the control register back.

`drm_dp_tunnel_alloc_bw()` delegates to `allocate_tunnel_bw()`, which rounds the requested kB/s value to the tunnel granularity, clears previous request status, writes `DP_REQUEST_BW`, waits up to three seconds on the manager waitqueue, and consumes `DP_TUNNELING_STATUS` success/failure bits. IRQ handling via `drm_dp_tunnel_handle_irq()` wakes the waitqueue for request completion and returns whether capability/estimated-bandwidth changes require a later `drm_dp_tunnel_update_state()` call.

State updates call `check_and_clear_status_change()`, reread the selected tunneling registers when needed, update DPRX caps, and recalculate group available bandwidth from allocated bandwidth plus the free bandwidth reported for the changed tunnel. The recalculation probes sibling tunnels in the group and marks them with IO error if they no longer respond.

Atomic state is per tunnel group. Setting stream bandwidth gets or creates a `drm_dp_tunnel_state`, stores per-stream bandwidth in a compact array indexed by a stream mask, and optionally removes state when the last stream is cleared. Atomic check walks all new group states, validates each tunnel against its max DPRX bandwidth, rounds each tunnel requirement to granularity, sums the group requirement, and compares it to `group->available_bw`.

## Dependencies
- Linux headers provide export support, ref tracking, types, krefs, lists, bitmaps, wait queues, allocation helpers, and compile-time debug conditionals.
- DRM atomic/private object helpers provide the per-group atomic state machinery.
- DP helper headers define DPCD register addresses, bit fields, link-rate conversion, maximum DPRX data-rate calculation, and tunneling UAPI-facing declarations.
- AUX/DPCD access helpers such as `drm_dp_dpcd_read_data()`, `drm_dp_dpcd_write_byte()`, `drm_dp_dpcd_read_byte()`, and `drm_dp_dpcd_probe()` are the hardware interface.

## Integration Points
- Display drivers create one tunnel manager per DRM device, detect tunnels on specific AUX channels, and retain tunnel references while assigning streams or managing link bandwidth.
- Driver HPD/IRQ code calls `drm_dp_tunnel_handle_irq()` when tunnel status bits are present, then calls `drm_dp_tunnel_update_state()` if the returned value indicates a state change.
- Atomic modeset code records bandwidth per stream with `drm_dp_tunnel_atomic_set_stream_bw()` and validates all tunnel group bandwidth constraints with `drm_dp_tunnel_atomic_check_stream_bws()`.
- Runtime link training or mode selection can query raw DPRX capabilities and group availability through the exported rate, lane-count, allocated bandwidth, and available bandwidth accessors.
- Debug integration uses `[DPTUN ...]` DRM logging, optional `CONFIG_DRM_DISPLAY_DP_TUNNEL_STATE_DEBUG` ref tracking, and optional stream-ID conflict warnings.
- The grouping model integrates with USB4 connection-manager semantics: a nonzero group ID is required for bandwidth allocation support, and all active tunnels in the group are considered together during accounting.

## Risks
- AUX/DPCD IO errors permanently mark a tunnel with `has_io_error`, after which management calls fail until the driver drops and optionally recreates the tunnel.
- Register validation is intentionally strict: changes in bandwidth allocation support, group ID, granularity, or unexpected allocated bandwidth can make state updates fail with `-EINVAL`.
- Group available bandwidth is estimated from hardware-reported per-tunnel values and may require probing sibling tunnels; disconnected or failed siblings are marked IO-error to avoid stale group accounting.
- Bandwidth requests rely on IRQ wakeups but also poll status while waiting; lost or delayed completion can return `-ETIMEDOUT`, and hardware failure maps to `-EIO` or `-ENOSPC`.
- Atomic stream state uses bit masks and compact arrays, so stream ID bounds and mask-to-index conversion must remain correct. The current bounds check compares against the bit width of the mask type, so off-by-one interpretation of the maximum stream ID would be risky.
- Manager destruction warns if tunnels remain in any group, so callers must destroy/drop tunnels before destroying the manager.
- Initial allocated bandwidth can be `-1` to mean undetermined. Callers must not confuse that sentinel with an actual negative allocation and should issue a first allocation request before relying on a defined value.

## Test/Build Signals
- All public helpers are exported with `EXPORT_SYMBOL`, so successful builds depend on `drm_dp_tunnel.h` declarations matching these definitions.
- `CONFIG_DRM_DISPLAY_DP_TUNNEL_STATE_DEBUG` enables reference tracking and duplicate stream-ID warnings, providing leak/conflict diagnostics in debug builds.
- Runtime diagnostics include detailed tunnel and group bandwidth logs with requested, allocated, DPRX maximum, and group available values.
- Atomic check failures return `-ENOSPC` with a failed stream mask, giving drivers a direct validation signal for modes that exceed DPRX or group tunnel bandwidth.
- Register validation and IO-error paths provide strong runtime smoke signals: unexpected DPCD state changes, sibling tunnel probe failures, and timeout/failure status bits are all surfaced as negative errors plus DRM debug output.
