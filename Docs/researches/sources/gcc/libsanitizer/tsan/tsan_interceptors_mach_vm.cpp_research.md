# Research: sources/gcc/libsanitizer/tsan/tsan_interceptors_mach_vm.cpp

## Purpose
Intercepts Darwin `mach_vm_allocate` and `mach_vm_deallocate` so user-space memory mappings do not collide with TSan shadow space and so shadow state is updated when mappings change.

## Important APIs/Data Structures
- `intersects_with_shadow(...)`: checks whether a requested fixed mapping overlaps non-application/shadow-protected space.
- `mach_vm_allocate` interceptor.
- `mach_vm_deallocate` interceptor.

## Control Flow
For allocations targeting the current task, the interceptor rejects fixed mappings that intersect TSan shadow by returning `KERN_NO_SPACE`. Successful allocations call `MemoryRangeImitateWriteOrResetRange` so TSan treats the new region as fresh user memory. Deallocations on the current task call the real function and then `UnmapShadow` for the released range.

## Dependencies
Depends on the interception library, TSan interceptor scaffolding, TSan platform memory classification (`IsAppMem`), and Mach VM APIs.

## Integration Points
This is a narrow but important Darwin integration point for user code or libraries that use Mach VM routines instead of higher-level mmap-style APIs.

## Risks
The overlap test assumes TSan’s application-memory classifier is authoritative for Mach VM allocations. Incorrect rejection or shadow unmapping would cause either spurious allocation failures or stale shadow metadata.

## Test/Build Signals
Behavior should be covered by Darwin memory-mapping tests, especially ones that allocate or deallocate via Mach VM APIs around shadow boundaries.
