# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mac_libcdep.cpp

## Purpose
This file provides the libc-dependent implementation of one Darwin-specific helper: forcibly reserving the upper portion of the process address space so sanitizers can constrain future mappings below a chosen maximum address.

## Important APIs/data structures
- `RestrictMemoryToMaxAddress(uptr max_address)`
- Uses `GetMaxUserVirtualAddress()` and `MmapFixedNoAccess(...)`.

## Control flow
- Compute `size_to_mmap` as the interval from `max_address` through the platform's maximum user virtual address.
- Map that interval with no-access permissions and a diagnostic label `"high gap"`.
- Assert that the fixed mapping succeeded with `CHECK(res != MAP_FAILED)`.

## Dependencies
- `sanitizer_mac.h` for the declaration and `GetMaxUserVirtualAddress`.
- Common sanitizer mapping helper `MmapFixedNoAccess`.
- Darwin `sys/mman.h`.

## Integration points
- Called from Darwin shadow-memory placement in `sanitizer_mac.cpp` when the normal address space is too fragmented to host the desired shadow region.
- The result changes future VM layout assumptions for the rest of the sanitizer runtime.

## Risks
- The function makes a large, irreversible reservation. If `max_address` is chosen incorrectly, it can destroy legitimate user address-space headroom.
- It assumes the remaining interval can be mapped in one shot and treats failure as fatal.

## Test/build signals
- Extremely small implementation; build success and successful shadow initialization are the main signals.
- The `CHECK` makes mapping failure immediately visible during runtime bring-up.
