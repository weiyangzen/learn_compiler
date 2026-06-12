# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/endian.c

## Purpose
Tests BPF endian conversion helpers or builtins for 16-, 32-, and 64-bit values.

## Important APIs/data structures
Uses `test_endian` skeleton, BSS inputs `in16`, `in32`, `in64`, and expected byte-swapped constants `OUT16`, `OUT32`, and `OUT64`.

## Control flow
The test opens/loads the skeleton, writes input constants into BSS, attaches or runs the BPF program, then validates output BSS fields against expected swapped values before cleanup.

## Dependencies
Requires generated skeleton and BPF-side endian conversion code.

## Integration points
Connects userspace BSS initialization with BPF arithmetic/helper results.

## Risks
Endian expectations are explicit; unusual host endianness may require BPF-side conditional handling.

## Test/build signals
Success is exact output constants for all three widths and clean skeleton lifecycle.
