# Research: sources/llvm-project/lldb/source/Utility/AddressableBits.cpp

## Purpose
`AddressableBits.cpp` implements storage and utility logic for targets where not all bits of an address-sized value are addressable memory bits. It records low-memory and high-memory addressable-bit counts and computes masks for non-address bits.

## Important APIs and data structures
- `AddressableBits::SetAddressableBits(uint32_t)` sets both low and high memory bit counts.
- `SetAddressableBits(uint32_t, uint32_t)` sets low and high memory counts independently.
- `SetLowmemAddressableBits()` and `SetHighmemAddressableBits()` mutate individual fields.
- `GetLowmemAddressableBits()` and `GetHighmemAddressableBits()` return current counts.
- `AddressableBitToMask()` converts an addressable-bit count into a mask of bits outside the addressable range.

## Control flow
Setters directly assign member fields. Getters return member fields. `AddressableBitToMask()` asserts that the requested bit count fits in `addr_t`; it returns zero when all 64 bits are addressable, otherwise it shifts `1ULL` left by the bit count, subtracts one to build the addressable-bit mask, and bitwise-negates it to produce the ignored/non-address mask.

## Dependencies
The file depends on `AddressableBits.h`, `lldb/lldb-types.h`, and `<cassert>`. The mask logic assumes `addr_t` width is compatible with the 64-bit special case and `1ULL` arithmetic.

## Integration points
Target architecture and memory-address normalization code can use `AddressableBits` to strip pointer tags or architecture-specific non-address bits from low and high memory addresses. The static mask helper is the primitive for constructing those masks.

## Risks
The special case checks `addressable_bits == 64`; if `addr_t` were not 64 bits, the assert allows only the actual width but the special case is fixed to 64. Shifting by the full width would be undefined, so the special case is essential for 64-bit `addr_t`. Callers must decide whether low-memory or high-memory bit counts apply before using masks.

## Test/build signals
Tests should cover setting shared and split low/high counts, masks for 0, common tag widths, and 64 addressable bits. Build coverage should compile the Utility component with assertions enabled and disabled.
