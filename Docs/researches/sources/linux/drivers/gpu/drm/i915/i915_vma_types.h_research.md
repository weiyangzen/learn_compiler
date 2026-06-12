# Research: sources/linux/drivers/gpu/drm/i915/i915_vma_types.h

## Purpose
This header defines the core `struct i915_vma` layout and the flag/pin-count encoding used by the i915 VMA subsystem. It also documents GGTT view semantics for normal, partial, rotated, and remapped object mappings.

## Important APIs/Data Structures
- `assert_i915_gem_gtt_types()` provides compile-time layout checks for GTT view metadata.
- `struct i915_vma` contains the drm-mm node, address space, backend ops, GEM object, pages, iomap, fence register, sizes, mmap offset, guard/fence/display alignment, atomic open count, flags, active tracker, page-reference state, resource pointer, view metadata, and list/rbtree links.
- Flag definitions encode pin count, bind bits, error state, GGTT status, fenceability, userfault, GGTT write, and scanout state.
- `I915_VMA_PAGES_BIAS` and related page-count encoding support page lifetime accounting.

## Control Flow
The type definition supports a lifecycle where an object can have multiple VMAs in different address spaces or GGTT views. The VMA starts unbound, gains pages and a drm-mm node during pin/bind, becomes active while requests reference it, may acquire fence/iomap/scanout state, then is unbound and detached before destruction.

## Dependencies
- Linux rbtree and DRM `drm_mm_node` for placement.
- GEM object type definitions for backing object ownership.
- `i915_gtt_view_types.h` for GGTT view union layout.
- `i915_vma_resource` for async bind/unbind snapshots.
- `i915_active`, list heads, refcounts, and atomic flags via included or transitive i915 types.

## Integration Points
- `i915_vma.c` is the primary implementation consumer of this layout.
- Display code depends on GGTT view documentation and scanout/fence fields.
- Address-space backends read `ops`, `vm`, `private`, page-size fields, and resource snapshots.
- Object VMA lookup uses `obj_link`, `obj_node`, and GGTT list handling.

## Risks
- The atomic `flags` field multiplexes pin counts and state bits, making bit allocation and overflow handling fragile.
- Structure layout is shared across many subsystems; adding fields can affect cache behavior and assumptions in hot paths.
- GGTT view size and union layout checks must remain correct so copied view metadata is unambiguous.
- Lifetime relies on object lifetime covering VMA lifetime rather than a standalone VMA refcount model for all uses.

## Test/Build Signals
- `BUILD_BUG_ON` checks validate view metadata sizes, offsets, and enum uniqueness assumptions.
- Debug assertions in implementation heavily exercise the flag layout defined here.
- The header's DOC block is a design signal for developers adding new GGTT view types.
