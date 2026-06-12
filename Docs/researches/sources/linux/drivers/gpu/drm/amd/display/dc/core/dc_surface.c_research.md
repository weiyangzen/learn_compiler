# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_surface.c

## Purpose

`dc_surface.c` implements lifetime, default initialization, status query, and shallow-copy helpers for DC plane-related public objects. In this file, "surface" is represented mostly by `struct dc_plane_state`; the same file also owns reference-counted allocation helpers for gamma, transfer function, and 3D LUT objects used by plane color management.

## Important APIs/Data Structures

- `dc_plane_construct()` initializes default plane color state: identity gamma, bypass input/shaper/blend transfer functions, cleared 3D LUT state, and premultiplied alpha enabled.
- `dc_create_plane_state()` allocates a zeroed `dc_plane_state`, initializes its `kref`, and binds it to the DC context.
- `dc_plane_get_status()` returns `struct dc_plane_status` after optionally clearing flip/histogram pending state and reading hardware-backed status.
- `dc_plane_get_pipe_mask()` maps a plane state to the HUBP instance bitmask in a supplied `dc_state`.
- `dc_plane_state_retain()` and `dc_plane_state_release()` manage `dc_plane_state::refcount`.
- `dc_create_gamma()`, `dc_gamma_retain()`, and `dc_gamma_release()` manage `struct dc_gamma`.
- `dc_create_transfer_func()`, `dc_transfer_func_retain()`, and `dc_transfer_func_release()` manage `struct dc_transfer_func`.
- `dc_create_3dlut_func()`, `dc_3dlut_func_retain()`, and `dc_3dlut_func_release()` manage `struct dc_3dlut`.
- `dc_plane_force_dcc_and_tiling_disable()` delegates DCC/tiling clearing to HWSS for every current pipe.
- `dc_plane_copy_config()` copies a full plane state while preserving the destination refcount.

## Control Flow

Plane creation allocates with `kvzalloc_obj`, initializes the embedded refcount, then calls `dc_plane_construct()` to set defaults that zero allocation alone would not express correctly. Destruction is currently a no-op because the embedded plane object does not own additional heap pointers in this file.

`dc_plane_get_status()` first validates `plane_state`, `ctx`, and `ctx->dc`, then looks in `dc->current_state` for the matching pipe. If the caller requested address status, it clears `is_flip_pending`; if histogram status was requested, it clears `cm_hist`. It then exits idle power state via `dc_exit_ips_for_hw_access()` and walks the current pipes again, invoking `dc->hwss.update_pending_status()` for address state and `dpp->funcs->dpp_cm_hist_read()` for histogram state when available.

`dc_plane_get_pipe_mask()` walks the `dc_state` pipe array up to `plane_state->ctx->dc->res_pool->pipe_count` and sets one bit per matching `pipe_ctx->plane_res.hubp->inst`. `dc_plane_force_dcc_and_tiling_disable()` similarly walks current pipes and calls `dc->hwss.clear_surface_dcc_and_tiling()` when that hook exists.

The retain/release helpers are thin `kref` wrappers. Free callbacks recover the containing object with `container_of()` and release the allocation with `kvfree()`. Gamma release additionally nulls the caller's pointer.

## Dependencies

- Includes public DC interfaces from `dc.h` and service allocation/logging support from `dm_services.h`.
- Includes private DC core types from `core_types.h`, `dc_plane_priv.h`, `transform.h`, and `dpp.h`.
- Depends on Linux-style `kref`, `container_of`, `memcpy`, `memset`, `GFP_ATOMIC`, `kvzalloc_obj`, `kvfree`, and `kfree`-family helpers supplied through the display/kernel environment.
- Uses `dc->current_state`, `dc->res_pool->pipe_count`, `pipe_ctx`, `hubp`, `dpp`, and HWSS callbacks.

## Integration Points

This file backs the plane and color-object declarations exposed in `dc.h`. Driver-manager code can create, retain, release, query, and update plane state through these APIs while the core uses pipe contexts and HWSS hooks to translate plane state into hardware status.

`dc_plane_get_status()` bridges public plane objects to active hardware state, including idle-power exit and DPP histogram reads. `dc_plane_get_pipe_mask()` is used by firmware-assisted flip paths that need a compact pipe topology mask for a plane. `dc_plane_copy_config()` supports update paths that preserve object identity while replacing configurable fields.

## Risks

- `dc_plane_state_retain()`, `dc_plane_state_release()`, `dc_gamma_retain()`, `dc_transfer_func_retain()`, and similar helpers assume non-null inputs.
- `dc_gamma_release()` dereferences `*gamma` before nulling it; callers must pass a valid pointer to a valid retained object.
- `dc_plane_copy_config()` is a raw struct copy and intentionally preserves only the destination refcount. If future `dc_plane_state` fields own references or heap memory, this helper can duplicate ownership incorrectly unless updated.
- `dc_plane_get_status()` clears status fields before reading fresh hardware state. A failed or absent hardware callback can leave status cleared rather than refreshed.
- `dc_plane_force_dcc_and_tiling_disable()` calls the HWSS clear hook for every pipe, leaving filtering responsibility to the hook.

## Test/Build Signals

Build coverage should come from compiling DC core users of `dc.h`, `dc_plane_priv.h`, and HWSS/DPP interfaces. Focused tests or instrumentation should verify default plane construction values, reference-count release paths, pipe-mask generation for single and split planes, `dc_plane_get_status()` behavior with address and histogram flags, and that raw plane copies preserve the destination refcount.
