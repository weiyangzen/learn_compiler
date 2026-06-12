# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_mmap.h

## Purpose
Declares selftest mmap helpers for DRM VMA offset nodes.

## Important APIs/Data Structures
- Forward declarations for `drm_i915_private`, `drm_vma_offset_node`, and `file`.
- Prototypes for `igt_mmap_offset()` and `igt_mmap_offset_with_file()`.

## Control Flow
No runtime flow exists in the header. Callers choose whether to supply a file or let the helper create a mock DRM file.

## Dependencies
Implementation depends on DRM file and VMA offset APIs; the header keeps includes minimal with `linux/types.h`.

## Integration Points
Included by selftests that validate GEM mmap behavior or need a mapped view through DRM offset machinery.

## Risks
The unsigned-long return convention mirrors mmap and requires callers to check error values appropriately.

## Test/Build Signals
Compile errors catch signature drift. Runtime behavior is defined by `igt_mmap.c`.
