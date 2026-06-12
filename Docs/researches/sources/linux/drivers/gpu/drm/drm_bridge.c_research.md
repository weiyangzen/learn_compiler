# Research: sources/linux/drivers/gpu/drm/drm_bridge.c

## Purpose

This file implements the DRM bridge core: registration, lifetime management, encoder-chain attachment, atomic bridge state support, bridge-chain mode sequencing, bus-format negotiation, connector-facing helpers, hotplug forwarding, device-tree lookup, and debugfs reporting. A bridge represents a non-userspace-visible device between an encoder and a downstream sink or another bridge.

## Important APIs/Data Structures

- Global bridge registries are `bridge_list` and `bridge_lingering_list`, protected by `bridge_lock`. Removed bridges move to the lingering list until their reference count reaches zero.
- Bridge unplug exclusion uses `DEFINE_STATIC_SRCU(drm_bridge_unplug_srcu)`, `drm_bridge_enter()`, `drm_bridge_exit()`, and `drm_bridge_unplug()`.
- Lifetime APIs include `__devm_drm_bridge_alloc()`, `drm_bridge_add()`, `devm_drm_bridge_add()`, `drm_bridge_remove()`, `drm_bridge_get()`, `drm_bridge_put()`, and `drm_bridge_clear_and_put()`.
- Attachment and chain APIs include `drm_bridge_attach()`, `drm_bridge_detach()`, `drm_bridge_chain_mode_valid()`, `drm_bridge_chain_mode_set()`, `drm_atomic_bridge_chain_disable()`, `drm_atomic_bridge_chain_post_disable()`, `drm_atomic_bridge_chain_pre_enable()`, and `drm_atomic_bridge_chain_enable()`.
- Atomic bridge state is integrated through `drm_bridge_priv_state_funcs`, `drm_bridge_atomic_create_priv_state()`, `drm_bridge_atomic_duplicate_priv_state()`, and `drm_bridge_atomic_destroy_priv_state()`.
- Connector-facing helpers are `drm_bridge_detect()`, `drm_bridge_get_modes()`, `drm_bridge_edid_read()`, `drm_bridge_hpd_enable()`, `drm_bridge_hpd_disable()`, and `drm_bridge_hpd_notify()`.

## Control Flow

- Allocation through `__devm_drm_bridge_alloc()` creates the driver container, initializes the embedded `struct drm_bridge`, and ties a devm action to `drm_bridge_put()`. Registration via `drm_bridge_add()` takes a reference and places the bridge in the global visible list.
- `drm_bridge_attach()` validates the encoder and optional previous bridge, takes a reference, links `chain_node` into either `encoder->bridge_chain` or the previous bridge's chain position, calls the bridge driver's `attach()` hook, and initializes bridge private state for atomic-capable bridges.
- `drm_bridge_detach()` reverses attachment by calling `detach()`, removing private object state, clearing encoder/device pointers, unlinking from the chain, and dropping the attachment reference.
- Mode validation and programming walk the bridge chain in specific directions. Mode validation and mode setting go downstream from the first bridge, while disable and post-disable/pre-enable sequencing has special handling for `pre_enable_prev_first` to support DSI host/peripheral ordering requirements.
- `drm_atomic_bridge_chain_check()` first selects compatible bus formats from the last bridge backward using `drm_atomic_bridge_chain_select_bus_fmts()` and `select_bus_fmt_recursive()`, then walks the chain in reverse, propagates bus flags, and invokes each bridge's `atomic_check()` or legacy `mode_fixup()`.
- HPD enable stores one callback under `bridge->hpd_mutex`, optional bridge hooks turn device-side detection on or off, and `drm_bridge_hpd_notify()` invokes the registered callback when the bridge driver reports a status change.
- Debugfs entry creation exposes either all registered and lingering bridges or bridges attached to a specific encoder.

## Dependencies

- Kernel facilities: `debugfs`, `mutex`, `srcu`, `kref`, lists, module exports, and device-tree support under `CONFIG_OF`.
- DRM core headers for atomic state, bridge definitions, debugfs, EDID, encoders, OF helpers, printers, and internal CRTC support.
- Bridge driver callbacks supplied through `struct drm_bridge_funcs` are required for most behavior; this file only coordinates the common core.

## Integration Points

- Display drivers call `drm_bridge_attach()` to connect encoders to bridge chains and usually rely on atomic helpers to call the chain validation and enable/disable helpers.
- Bridge drivers call `drm_bridge_add()` or `devm_drm_bridge_add()` after allocation and may implement connector-related operations that are consumed by bridge connectors or display drivers.
- Device-tree users find bridge instances with `of_drm_find_and_get_bridge()`. The older `of_drm_find_bridge()` is retained but explicitly unsafe because it drops the reference before returning.
- Connector hotplug integration is callback-based through `drm_bridge_hpd_enable()` and `drm_bridge_hpd_notify()`.

## Risks

- Bridge lifetime is subtle: registration, attachment, devm cleanup, lingering-list tracking, and downstream `next_bridge` references all interact. Dropping a reference too early can expose use-after-free windows.
- `of_drm_find_bridge()` intentionally preserves historical non-refcounted semantics and is risky for new callers.
- Chain ordering is hardware-sensitive, especially DSI `pre_enable_prev_first` behavior. Incorrect order can power hardware in an invalid lane state.
- Bus-format negotiation tolerates missing hooks by using `MEDIA_BUS_FMT_FIXED`, which is pragmatic but can hide incompatible bridge combinations until driver-specific `atomic_check()` fails.
- HPD only allows one callback at a time; callers must pair enable and disable correctly.

## Test/Build Signals

- Build signals are the exported symbols and `MODULE_DESCRIPTION("DRM bridge infrastructure")`; many DRM bridge and panel drivers link against these helpers.
- Runtime signals include `/sys/kernel/debug/dri/.../bridges` debugfs output for global and encoder-local bridge lists.
- Atomic modeset testing should exercise bridge state creation, bus-format negotiation, reverse `atomic_check()` order, and enable/disable ordering.
- Device-tree probing should verify that `of_drm_find_and_get_bridge()` returns a referenced bridge and that hot-unplug paths reject new `drm_bridge_enter()` sections after `drm_bridge_unplug()`.
