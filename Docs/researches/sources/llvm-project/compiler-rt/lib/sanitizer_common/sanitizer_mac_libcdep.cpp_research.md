# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mac_libcdep.cpp

## Purpose
`sanitizer_mac_libcdep.cpp` provides the small Apple libc-dependent helper that restricts the usable virtual address space after dynamic shadow placement cannot fit under the current maximum.

## Important APIs/Data Structures
- `RestrictMemoryToMaxAddress(uptr max_address)` maps the high virtual-address interval above `max_address` as inaccessible memory.
- It calls `GetMaxUserVirtualAddress` to compute the current upper bound and `MmapFixedNoAccess` to reserve the high gap.

## Control Flow
The implementation computes `size_to_mmap = GetMaxUserVirtualAddress() + 1 - max_address`, reserves `[max_address, max_user + 1)` with no access, and checks that the mapping did not fail. It is only compiled for `SANITIZER_APPLE`.

## Dependencies
The file includes `sanitizer_mac.h` and `<sys/mman.h>`. It depends on sanitizer_common mmap helpers and Apple-specific address-limit functions from `sanitizer_mac.cpp`.

## Integration Points
`MapDynamicShadow` in `sanitizer_mac.cpp` calls this function when no large enough shadow gap exists. By reserving the high gap, sanitizer shadow layout can reduce the app-visible address space and retry placement.

## Risks
The calculation assumes `max_address` is below or equal to the current maximum user address. A bad value can underflow the size or reserve the wrong range. Because the mapping is fixed and inaccessible, misuse can collide with legitimate mappings if called outside the intended early initialization window.

## Test/Build Signals
Signals include Apple builds with dynamic shadow support and runtime tests that force the retry path in `MapDynamicShadow`. Verifying that high addresses become unavailable and that shadow placement succeeds after restriction is the key behavioral check.
