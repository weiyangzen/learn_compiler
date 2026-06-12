# Research: sources/linux/tools/testing/selftests/kvm/include/s390/diag318_test_handler.h

## Purpose
Declares a guest handler helper for testing the s390x DIAGNOSE 0x0318 instruction.

## Important APIs/data structures
`get_diag318_info()` returns a `u64` value associated with DIAG 0x318 test handling.

## Control flow
A test or guest handler calls `get_diag318_info()` to retrieve information populated by the DIAG 0x318 path; this header only exposes the symbol.

## Dependencies
Uses `u64`, expected to be available through surrounding selftest include context or kernel types.

## Integration points
Supports s390 diagnostic-instruction selftests and links with the corresponding test handler implementation.

## Risks
The declaration is minimal; type availability and implementation linkage are external. ABI meaning of the returned bits is not described here.

## Test/build signals
Link failures indicate missing handler implementation; runtime DIAG 0x318 tests validate returned content.
