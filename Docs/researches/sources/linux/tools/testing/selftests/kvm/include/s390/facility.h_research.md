# Research: sources/linux/tools/testing/selftests/kvm/include/s390/facility.h

## Purpose
Provides s390x STFLE facility-bit discovery helpers for guest/selftest code.

## Important APIs/data structures
`NB_STFL_DOUBLEWORDS`, external `stfl_doublewords[]` and `stfle_flag`, `test_bit_inv()`, `stfle()`, `setup_facilities()`, and `test_facility()`.

## Control flow
`test_facility()` lazily runs `setup_facilities()`, which executes the STFLE instruction into the global array, then tests the requested inverted bit numbering.

## Dependencies
Includes `linux/bitops.h`; relies on s390 inline assembly for `.insn s,0xb2b00000`.

## Integration points
Used by s390 KVM tests to gate optional facility behavior before executing facility-dependent instructions.

## Risks
Facility bit numbering is endian/inverted relative to normal bit helpers, hence `test_bit_inv()`. Global lazy state is not synchronized for concurrent callers.

## Test/build signals
Requires s390 assembler support; facility-gated tests should skip or branch based on `test_facility()`.
