# Research: sources/linux/arch/arm64/include/uapi/asm/statfs.h

## Purpose
- Adjusts ARM64 compat `statfs64` packing requirements before including the generic statfs UAPI.

## Important APIs/data structures
- `ARCH_PACK_COMPAT_STATFS64` expands to `__attribute__((packed,aligned(4)))`, after which `asm-generic/statfs.h` can use it for compat structure layout.

## Control flow
- Compile-time only; structure declarations in the generic header pick up this architecture-specific packing attribute.

## Dependencies
- Depends on `asm-generic/statfs.h`.

## Integration points
- Important for 32-bit compatibility structures passed across the syscall boundary.

## Risks
- Packing mismatches usually do not fail at compile time but break compat statfs decoding in user space.

## Test/build signals
- Compat ABI tests and headers-install validation are the relevant signals.
