# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_mmap.c

## Purpose
Provides selftest helpers for mapping a DRM VMA offset as if userspace had opened the i915 DRM device.

## Important APIs/Data Structures
- `igt_mmap_offset_with_file()`: maps a VMA offset using a supplied `struct file`.
- `igt_mmap_offset()`: creates a mock DRM file and delegates to the file-specific helper.
- Uses `drm_vma_offset_node`, `drm_vma_node_allow()`, `vm_mmap()`, and `drm_vma_node_revoke()`.

## Control Flow
The helper looks up the exact VMA node under the DRM VMA offset manager lock, grants temporary file access to the node, calls `vm_mmap()`, revokes access, and returns either the mapped address or a negative error encoded in `unsigned long`. The wrapper obtains a mock file for `/dev/dri/card0`-style access and releases it after mapping.

## Dependencies
Depends on DRM file/VMA offset management, i915 driver state, mock DRM file support, and the Linux mmap API.

## Integration Points
Used by selftests that need to exercise mmap paths without a real userspace process or open file descriptor.

## Risks
Permissions must be revoked after mapping to avoid leaking access between tests. The exact lookup uses page units, so offset/size alignment must be correct. Return type follows mmap conventions where error values may be encoded in an address-sized integer.

## Test/Build Signals
Runtime failure logs missing VMA nodes and returns `-ENOENT` or permission/mmap errors. Build failures indicate DRM VMA API drift.
