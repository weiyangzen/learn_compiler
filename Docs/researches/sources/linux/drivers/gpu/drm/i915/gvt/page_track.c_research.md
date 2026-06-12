# Research: sources/linux/drivers/gpu/drm/i915/gvt/page_track.c

## Purpose
This file implements GVT's per-vGPU logical page tracking registry. It lets GVT subsystems register callbacks for guest page writes, enable or disable KVM write protection for those pages, and dispatch trapped writes back to the registered handler.

## Important APIs/Data Structures
- `intel_vgpu_find_page_track()` looks up a GFN in `vgpu->page_track_tree`.
- `intel_vgpu_register_page_track()` allocates and inserts a `struct intel_vgpu_page_track` with handler and private data.
- `intel_vgpu_unregister_page_track()` removes a track record and removes KVM write protection if active.
- `intel_vgpu_enable_page_track()` and `intel_vgpu_disable_page_track()` toggle write tracking through KVMGT.
- `intel_vgpu_page_track_handler()` dispatches a trapped write to the registered per-page handler.

## Control Flow
Registration checks for an existing record, allocates a track object, stores callback/private data, and inserts it into the radix tree keyed by GFN. Enabling finds the record, calls `intel_gvt_page_track_add()`, and marks the record tracked. Disabling calls `intel_gvt_page_track_remove()` and clears the flag. Unregister removes the radix-tree entry, disables active tracking, and frees the record.

When KVM reports a write to a protected page, `intel_vgpu_page_track_handler()` locates the GFN record from `gpa >> PAGE_SHIFT`. If the vGPU is in failsafe mode, it removes write protection to prevent future traps. Otherwise it calls the registered handler and logs failures.

## Dependencies
The implementation depends on GVT vGPU state, Linux radix trees, allocation helpers, and the KVMGT bridge functions `intel_gvt_page_track_add()` and `intel_gvt_page_track_remove()` defined in `kvmgt.c`.

## Integration Points
- `kvmgt.c` owns actual KVM write-protect operations and calls this file's handler from its page-track notifier.
- GTT or shadow page-table code can register pages whose guest writes need emulation.
- vGPU lifecycle code must initialize and destroy the radix tree around these helpers.

## Risks
The registry has no internal locking; callers rely on the vGPU lock or higher-level synchronization. Register/unregister and enable/disable state must stay aligned with KVM's protected GFN table, especially on detach or failsafe paths. Handler failures are logged but not otherwise recovered locally. Removing protection in failsafe mode prevents trap storms but also stops observing future writes to that page.

## Test/Build Signals
Build coverage verifies the page-track callback signature and KVMGT bridge prototypes. Runtime validation should cover register/enable/write callback/disable/unregister cycles, duplicate registration returning `-EEXIST`, missing records returning `-ENXIO`, and clean detach with no stale protected GFNs.
