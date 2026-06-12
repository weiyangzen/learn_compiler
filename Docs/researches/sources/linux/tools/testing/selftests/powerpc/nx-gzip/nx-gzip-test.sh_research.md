# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/nx-gzip-test.sh

## Purpose
Acts as the kselftest wrapper for NX-GZIP by checking device availability and running compression/decompression validation.

## Important APIs/Data Structures
Uses `/dev/crypto/nx-gzip` access as the gate, `cleanup()` for temporary files, and exits with skip code `4` when the device is not writable.

## Control Flow
The script checks the NX-GZIP device, enables `set -e`, creates temporary input/output artifacts, runs `gzfht_test` to compress, runs `gunz_test` to decompress, compares results, and removes temporary files in cleanup.

## Dependencies
Requires bash, writable NX-GZIP device node, generated `gzfht_test` and `gunz_test` binaries, and standard file comparison utilities.

## Integration Points
Listed as `TEST_PROGS` so the selftest runner executes this wrapper rather than the helper binaries directly.

## Risks
Device permissions and hardware availability dominate runtime behavior. Cleanup must handle early failures because `set -e` exits on command errors.

## Test/Build Signals
Expected skip when the device is unavailable; pass when compressed/decompressed output matches the original input.
