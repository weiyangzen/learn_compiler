# Research: sources/linux/arch/arm64/include/asm/shmparam.h

## Purpose
This header defines arm64 shared-memory alignment rules, especially the special compat-task alignment requirement.

## Important APIs/data structures
The key export is `COMPAT_SHMLBA`, defined as `4 * PAGE_SIZE`, and the inclusion of `asm-generic/shmparam.h` for the default native definitions.

## Control flow
There is no runtime logic. The comments explain the policy choice: compat IPC syscalls keep a legacy 16 KiB alignment, while native arm64 can safely use `PAGE_SIZE` because there are no aliasing D-caches.

## Dependencies
It depends on page-size definitions and the generic shared-memory parameter header.

## Integration points
System V shared-memory code and compat IPC syscall paths use these constants when validating or computing alignment.

## Risks
Changing this value affects userspace-visible ABI for compat tasks. The rationale is architectural cache behavior, so it must stay aligned with real arm64 cache assumptions.

## Test/build signals
Validation comes from shm alignment behavior in native and compat userspace. There are no local assertions.
