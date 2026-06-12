# Research: sources/linux/drivers/gpu/drm/drm_client.c

## Purpose

This file implements the core helpers for in-kernel DRM clients such as fbdev or bootsplash. It creates internal DRM files, registers client state, manages client modeset scaffolding, and provides GEM-backed framebuffer buffer helpers.

## Important APIs/Data Structures

- Client lifecycle APIs are `drm_client_init()`, `drm_client_register()`, and `drm_client_release()`.
- Internal file handling is performed by `drm_client_open()` and `drm_client_close()`, which manage `dev->filelist_internal`.
- Buffer APIs include `drm_client_buffer_create()`, `drm_client_buffer_create_dumb()`, `drm_client_buffer_delete()`, `drm_client_buffer_vmap_local()`, `drm_client_buffer_vunmap_local()`, `drm_client_buffer_vmap()`, `drm_client_buffer_vunmap()`, and `drm_client_buffer_flush()`.
- The main data structures are `struct drm_client_dev`, `struct drm_client_funcs`, `struct drm_client_buffer`, `struct drm_file`, `struct drm_gem_object`, and `struct drm_framebuffer`.

## Control Flow

- `drm_client_init()` rejects devices without modeset or dumb-buffer support, stores client metadata, creates the client's modeset array, opens an internal DRM file, and takes a device reference.
- `drm_client_register()` adds the client to `dev->clientlist` under `clientlist_mutex` and immediately invokes the hotplug callback if present, so pre-existing displays can be configured.
- `drm_client_release()` frees modeset state, closes the internal file, calls an optional client `free()` hook, and drops the device reference.
- `drm_client_buffer_create_dumb()` creates a dumb buffer, wraps it in a framebuffer through `drm_client_buffer_create()`, then destroys the user handle to avoid a circular GEM handle dependency.
- `drm_client_buffer_create()` looks up the GEM object from the internal client file, adds an FB with `drm_mode_addfb2()`, looks up the framebuffer object, labels it with the client name, and records GEM/FB references in `struct drm_client_buffer`.
- Mapping helpers wrap `drm_gem_vmap*()` and `drm_gem_vunmap*()`. Local mapping keeps the GEM lock held until the paired local vunmap; long-term mapping uses the unlocked GEM helpers.
- `drm_client_buffer_flush()` calls a framebuffer `dirty()` hook for either a specific rectangle or the whole buffer.

## Dependencies

- DRM file, mode, framebuffer, GEM, GEM framebuffer helper, fourcc, device, driver, and client interfaces.
- Dumb-buffer driver hooks, especially `dev->driver->dumb_create`.
- `iosys_map` for abstracting mapped system or I/O memory.
- Client modeset helpers implemented in `drm_client_modeset.c`.

## Integration Points

- Internal clients initialize with `drm_client_init()`, then use `drm_client_register()` to join hotplug, suspend, resume, restore, and unregister handling from `drm_client_event.c`.
- fbdev-style clients use the dumb-buffer helpers to allocate scanout buffers and use the mapping/flush helpers for CPU drawing.
- The internal `drm_file` lets kernel clients reuse normal GEM handle, addfb, rmfb, and dumb-buffer paths without exposing a userspace file descriptor.

## Risks

- Registering before client state is ready can trigger an immediate hotplug callback into incomplete client code.
- Buffer mappings are not refcounted. Callers must pair vmap/vunmap correctly and distinguish local locked mappings from long-term mappings.
- `drm_client_buffer_delete()` assumes `buffer->fb` is valid and removes the framebuffer before dropping the GEM reference; error handling logs rmfb failures but continues teardown.
- The client cannot generally self-release; lifecycle is tied to device unregister, with fbdev as a documented exception.

## Test/Build Signals

- Build signal is successful export of the client lifecycle and buffer helper symbols.
- Runtime signals include internal client names in debugfs from `drm_client_event.c`, successful dumb FB creation, valid CPU mapping, and dirty callbacks for drivers that need explicit flushes.
- Error-path tests should cover unsupported devices, GEM lookup failure, addfb failure, vmap failure, and hotplug callback errors during registration.
