# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_gtt.h

## Purpose
This header declares common GTT page mapping and virtual-address placement helpers and defines pin/placement flags shared by VMA binding code.

## Important APIs/Data Structures
- `I915_COLOR_UNEVICTABLE` marks address-space nodes that cannot be evicted because they are not normal VMAs.
- `i915_gem_gtt_prepare_pages()` and `i915_gem_gtt_finish_pages()` wrap DMA map/unmap for object page tables.
- `i915_gem_gtt_reserve()` reserves an exact DRM MM node.
- `i915_gem_gtt_insert()` inserts a node by search and eviction.
- Flags include `PIN_NOEVICT`, `PIN_NOSEARCH`, `PIN_NONBLOCK`, `PIN_MAPPABLE`, `PIN_ZONE_4G`, `PIN_HIGH`, offset controls, `PIN_VALIDATE`, `PIN_GLOBAL`, `PIN_USER`, and `PIN_OFFSET_MASK`.

## Control Flow
No runtime flow is implemented here. The flags control the implementation in GTT/VMA code: whether eviction/search is allowed, whether placement is mappable or high, whether an offset is fixed/bias/guarded, and whether the bind is global or per-user.

## Dependencies
It includes io-mapping, Linux types, DRM MM, GT GTT constants, and i915 scatterlist helpers. It forward declares object, address-space, and ww context types.

## Integration Points
GEM object page setup, VMA pinning, execbuf binding, display GGTT pinning, and eviction code all share these declarations and flags.

## Risks
Flag bit assignments are part of internal cross-file contracts. Changing semantics can break placement, mmap aperture behavior, or global/local bind tracking. `PIN_OFFSET_MASK` overlaps address bits by design and must remain aligned with GTT page masking.

## Test/Build Signals
Builds catch declaration drift. Placement selftests, execbuf softpin tests, mmap/GGTT tests, and display pinning exercise the flags.
