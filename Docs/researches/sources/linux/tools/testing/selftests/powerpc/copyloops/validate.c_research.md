# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/validate.c

## Purpose
Generic byte-copy validator for copyuser, memcpy, and copy_mc assembly loops.

## Important APIs/Data Structures
Defines buffer sizing/redzone constants, `COPY_LOOP` prototype, `do_one`, `test_copy_loop`, and `main`; uses poison bytes, malloc, memset, memcmp, and the PowerPC harness.

## Control Flow
`test_copy_loop` allocates source/destination buffers, sweeps source and destination offsets and lengths, calls the selected `COPY_LOOP`, and verifies copied bytes plus redzones and return values.

## Dependencies
Depends on a Makefile-defined `COPY_LOOP`, standard memory APIs, and `utils.h`/`test_harness`.

## Integration Points
Reused by many copyloops targets, allowing one validator to test multiple assembly implementations selected at compile time.

## Risks
The validator assumes normal copy loops return zero for success except variants with copy-user semantics. Threshold handling such as VMX copy size must match compiled target expectations.

## Test/Build Signals
Harness success indicates all size/offset combinations passed. Failures print context around corrupted bytes or unexpected return counts.
