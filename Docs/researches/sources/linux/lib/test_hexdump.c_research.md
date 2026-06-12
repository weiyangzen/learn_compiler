# Research: sources/linux/lib/test_hexdump.c

## Purpose
- Self-tests `hex_dump_to_buffer()` formatting for different row sizes, group sizes, endianness expectations, ASCII output, and truncated output buffers.

## Important APIs/Data Structures
- `data_b` and `data_a` are fixed binary and printable reference data.
- `test_data_1`, `test_data_2_*`, `test_data_4_*`, and `test_data_8_*` are expected hex tokens for each group size and endianness.
- `test_hexdump_prepare_test()` builds an expected formatted string.
- `test_hexdump()` compares full output, while `test_hexdump_overflow()` checks return values and truncation behavior.

## Control Flow
- Module init picks random 16- or 32-byte row sizes and random lengths for normal format tests with and without ASCII.
- It then iterates buffer lengths from zero through the maximum test buffer size and verifies overflow/truncation cases for ASCII and non-ASCII modes.
- Each mismatch logs the input parameters, actual output, expected output, and increments the failure counter.

## Dependencies
- Depends on `hex_dump_to_buffer()`, random number helpers, endian configuration, string helpers, and module init infrastructure.
- Expected output changes based on `CONFIG_CPU_BIG_ENDIAN`.

## Integration Points
- Runs at module load as a focused regression test for `lib/hexdump.c` behavior.
- Kernel logs provide the pass/fail summary and details for failures.

## Risks
- Randomized lengths improve coverage but can make a specific failure input non-repeatable without captured logs.
- The overflow calculations assume the input length is rounded to a multiple of group size.

## Test/Build Signals
- Pass signal is `all N tests passed` and module init returning 0.
- Failure signal is `failed X out of N tests` with `-EINVAL` returned from init.
