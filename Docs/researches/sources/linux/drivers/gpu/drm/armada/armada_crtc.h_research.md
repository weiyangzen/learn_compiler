# Research: sources/linux/drivers/gpu/drm/armada/armada_crtc.h

## Purpose
Defines Armada CRTC private state, register-update queue helpers, clock-selection structures, and shared CRTC/variant declarations.

## Important APIs/Data Structures
- `struct armada_regs` represents one masked register write.
- `armada_reg_queue_mod()`, `armada_reg_queue_set()`, and `armada_reg_queue_end()` build register-update arrays.
- `struct armada_crtc` embeds `struct drm_crtc` plus variant data, MMIO base, clock, interlace timing cache, cursor state, IRQ state, pending event, and atomic register queue.
- `struct armada_clocking_params` and `struct armada_clk_result` drive variant clock selection.
- Declares `armada_drm_crtc_update_regs()` and `armada_crtc_select_clock()`.

## Control Flow
The header has no standalone execution, but its queue macros are used during modeset and plane atomic update paths to batch register writes that are later applied immediately or on frame-done IRQ.

## Dependencies
- DRM CRTC type definitions.
- Linux clock/platform declarations supplied by implementation files.

## Integration Points
- `armada_crtc.c` owns the main structure and register queue.
- Variant files such as `armada_510.c` consume clocking structures and attach `variant_data`.
- Plane/overlay code can queue register writes through the CRTC queue.

## Risks
- The queue macros increment an index without bounds checking; callers must stay within `atomic_regs[32]`.
- `armada_reg_queue_mod()` stores `mask = ~_m`, matching the update helper’s read-mask semantics; misuse can invert intent.
- Shared cursor and IRQ fields require the locking discipline used in `armada_crtc.c`.

## Test/Build Signals
- Build catches structure field and prototype mismatches across Armada files.
- Runtime symptoms of queue misuse include wrong register writes, missed frame updates, or corrupted cursor state.
