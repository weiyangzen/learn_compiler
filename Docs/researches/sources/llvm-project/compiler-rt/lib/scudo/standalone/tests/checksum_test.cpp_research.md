# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/checksum_test.cpp

## Purpose
`checksum_test.cpp` verifies that Scudo's software and optional hardware checksum functions respond to bit flips in deterministic input data.

## Important APIs and Data Structures
`computeSoftwareChecksum` folds an array through `computeBSDChecksum` starting from the low 16 bits of the seed. `computeHardwareChecksum` folds through `computeHardwareCRC32` and compresses the CRC to 16 bits. `verifyChecksumFunctionBitFlip<F>` is a template that tests either implementation.

## Control Flow
The verifier fills a fixed array with `0xaa`, computes a reference checksum, flips each bit in each word one at a time, recomputes the checksum, counts accidental matches, restores the bit, and allows at most two identical checksums. The test always runs the software verifier and runs the hardware verifier only when the symbol is present and `hasHardwareCRC32()` returns true.

## Dependencies
The file includes the Scudo unit-test harness, `checksum.h`, and `<string.h>`.

## Integration Points
Chunk header integrity uses Scudo checksums. This test supports the chunk tests by validating the lower-level checksum functions used to detect header corruption.

## Risks
The test is probabilistic in spirit but deterministic in data. It checks sensitivity to single-bit flips, not collision resistance against adversarial changes. Hardware CRC coverage is platform-dependent.

## Test and Build Signals
The test runs under `ScudoChecksumTest.ChecksumFunctions`. Passing signals that software checksum and available hardware CRC paths detect almost all single-bit changes in the tested word array.
