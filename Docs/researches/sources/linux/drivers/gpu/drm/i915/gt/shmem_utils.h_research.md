# Research: sources/linux/drivers/gpu/drm/i915/gt/shmem_utils.h

## Purpose
This header declares the GT shmem utility API for file-backed data creation and transfer.

## Important APIs/Data Structures
It forward declares `struct iosys_map`, `struct drm_i915_gem_object`, and `struct file`, then exposes creation, pin-map, unpin, read-to-map, read, and write helpers.

## Control Flow
The header contains no executable flow. Its role is to provide function contracts implemented by `shmem_utils.c`.

## Dependencies
It depends on kernel `loff_t` and `size_t` types from included contexts and on users including the correct object/map definitions when dereferencing those types.

## Integration Points
The declarations are consumed by GuC ADS code and shmem selftests. They form the stable local interface for shmem file operations inside GT code.

## Risks
The API uses raw `void *` buffers and file offsets, so callers must supply valid lengths and matching map types. Mapping lifecycle is explicit and easy to leak if `shmem_unpin_map()` is skipped.

## Test/Build Signals
Build success confirms prototype compatibility. Runtime behavior is tested through users such as `st_shmem_utils.c`.
