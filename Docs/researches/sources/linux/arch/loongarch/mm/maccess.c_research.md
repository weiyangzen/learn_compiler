# Research: sources/linux/arch/loongarch/mm/maccess.c

## Purpose
This file defines the architecture policy for `copy_from_kernel_nofault_allowed()`, deciding whether an address may be safely probed with nofault kernel reads.

## Important APIs/data structures
- `copy_from_kernel_nofault_allowed(const void *unsafe_src, size_t size)`.

## Control flow
- The function checks only the top address bit: if it is set, the address is treated as kernel space and the nofault copy is allowed.
- `size` is unused.

## Dependencies
- Generic nofault/uaccess declarations from `linux/uaccess.h`.
- Word-size constant `BITS_PER_LONG`.

## Integration points
- Consulted by generic nofault access helpers before attempting speculative kernel reads.
- Encodes the LoongArch kernel/user split assumption based on virtual address sign bit.

## Risks
- The policy is intentionally coarse; if future address-layout changes make the high-bit test insufficient, unsafe ranges could be accepted.
- Ignoring `size` means range-end overflow or mixed-range accesses are not filtered here.

## Test/build signals
- Runtime signal: kernel nofault-copy users should reject user addresses and accept canonical kernel addresses.
- Structural signal: very small implementation, so correctness depends on stable address-space conventions.
