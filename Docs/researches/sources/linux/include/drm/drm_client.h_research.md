# Research: sources/linux/include/drm/drm_client.h

## Purpose
This header defines the DRM in-kernel client abstraction used by helpers such as fbdev emulation or panic/console-style display clients. It provides client lifecycle callbacks, modeset management, dumb/client buffer helpers, and connector/modeset iteration macros.

## Important APIs/data structures
- `struct drm_client_funcs` provides optional `free`, `unregister`, `restore`, `hotplug`, `suspend`, and `resume` callbacks.
- `struct drm_client_dev` stores the parent device, name, list node, callback table, DRM file, modeset mutex, modeset array, and suspend/hotplug failure state.
- `struct drm_client_buffer` wraps a client GEM/framebuffer allocation, virtual mapping, and backing framebuffer.
- APIs cover client init/release/register, buffer create/delete/flush/map/unmap, modeset create/free/probe/check/commit/DPMS/vblank wait, and rotation query.
- Iteration macros traverse client modesets and connector iterators excluding writeback connectors.

## Control flow
A client initializes against a DRM device, registers, probes connectors and modesets, creates a framebuffer or dumb buffer, maps it for CPU access if needed, and commits modesets. Hotplug, lastclose restore, suspend, and resume events dispatch through client callbacks or event helper code.

## Dependencies
The header includes `iosys-map`, lockdep, mutex, types, `drm_connector.h`, and `drm_crtc.h`. It references DRM files, GEM objects, framebuffers, minors, modules, rectangles, and mode sets.

## Integration points
DRM fbdev helpers and other in-kernel display clients use this layer to avoid open-coding KMS setup. `drm_client_event.h` declares the device-level event fanout into these client callbacks.

## Risks
Clients must serialize modeset access with `modeset_mutex`; the modeset iterator asserts that lock. Restore callbacks are not automatically excluded from concurrent userspace opens, so clients may need internal master acquisition. Buffer `gem` is marked legacy and should not be used by new code because framebuffer references already own GEM objects.

## Test/build signals
Build coverage comes from DRM client and fbdev helper configurations. Runtime signals include fbdev emulation startup, hotplug reprobe, suspend/resume recovery, lastclose restore, dumb buffer flush/map paths, and no lockdep warnings around modeset iteration.
