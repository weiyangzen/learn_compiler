# Research: sources/linux/drivers/mtd/tests/mtd_nandecctest.c

## Purpose
This module tests the software Hamming NAND ECC implementation without requiring a real MTD device. It injects controlled data/ECC bit errors and verifies correction or detection behavior for 256-byte and 512-byte blocks.

## Important APIs/data structures
`struct nand_ecc_test` describes each case with a name, prepare function, and verify function. The test table covers no error, single-bit data correction, single-bit ECC correction, double-bit data detection, data-plus-ECC detection, and double-bit ECC detection. It calls `ecc_sw_hamming_calculate()` and `ecc_sw_hamming_correct()`.

## Control flow
Module init runs `nand_ecc_test_run(256)` and then `nand_ecc_test_run(512)`. Each run allocates data/ECC buffers, generates random correct data, calculates ECC, mutates data/ECC according to each case, verifies the expected return code and data contents, and prints `ok` or `not ok`. If raw NAND is not enabled, the run function returns success without tests.

## Dependencies
The active test depends on `CONFIG_MTD_RAW_NAND`, `linux/mtd/nand-ecc-sw-hamming.h`, random byte generation, bit operations, and `mtdtest_relax()` from `mtd_test.h`.

## Integration points
It is built by the MTD tests Makefile as `mtd_nandecctest`. It validates ECC helpers used by raw NAND drivers and reports through module init return status and kernel logs.

## Risks
Randomized bit positions improve coverage but can make failures require captured hexdumps for reproduction. Big-endian bit injection uses `__change_bit_le()` mapping, so endian-specific mistakes would hide or create false failures.

## Test/build signals
Successful load prints `ok - <case>-256` and `ok - <case>-512` lines. Failure prints `not ok`, dumps error/correct data and ECC, and module init returns an error. If raw NAND is disabled, the module builds but effectively no-ops.
