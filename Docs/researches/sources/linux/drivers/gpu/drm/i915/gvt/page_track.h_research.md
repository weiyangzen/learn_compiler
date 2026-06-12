# Research: sources/linux/drivers/gpu/drm/i915/gvt/page_track.h

## Purpose
This header defines the logical page tracking interface used by GVT subsystems that need callbacks when a guest writes selected pages. It declares the handler callback type, track record structure, and registry/control functions.

## Important APIs/Data Structures
- `gvt_page_track_handler_t` is the callback signature for trapped writes, receiving the track record, GPA, data buffer, and byte count.
- `struct intel_vgpu_page_track` stores the handler, active tracking flag, and private data.
- Declared APIs cover lookup, registration, unregistration, enable, disable, and trapped-write dispatch.

## Control Flow
Callers register a GFN and callback, enable tracking when KVM write protection should be active, and receive callbacks through `intel_vgpu_page_track_handler()`. Callers disable or unregister tracking when the page no longer needs trapping.

## Dependencies
The header includes `linux/types.h` and forward-declares `struct intel_vgpu`. It is implemented by `page_track.c` and connected to KVM write tracking by `kvmgt.c`.

## Integration Points
- `page_track.c` implements the declared registry.
- `kvmgt.c` calls the dispatch function from its KVM page-track notifier and supplies the add/remove backend.
- GTT/shadow page-table code can store domain-specific state in `priv_data`.

## Risks
The callback receives raw write data and length from the notifier path, so handlers must validate offsets and sizes. The `tracked` flag mirrors external KVM state and can become stale if lifecycle cleanup misses a path. Because the structure has only a single callback/private pointer, multiple independent users of the same GFN need external coordination.

## Test/Build Signals
Compiler coverage checks callback signature consistency. Runtime signals come from successful KVM write-protect registration, callback delivery on guest writes, and absence of stale entries on vGPU teardown.
