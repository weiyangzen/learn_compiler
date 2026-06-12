# Research: sources/linux/fs/xfs/xfs_dahash_test.c

## Purpose
Provides an init-time self-test for XFS directory/attribute hash functions, covering both normal and ASCII case-insensitive hashing.

## Important APIs/Data Structures
`test_buf` is a 4096-byte aligned random data array stored in `__initdata`. `struct dahash_test` records a start offset, length, expected `xfs_da_hashname` result, and expected `xfs_ascii_ci_hashname` result. `xfs_dahash_test` is the exported init function that executes all test cases.

## Control Flow
At init, `xfs_dahash_test` iterates over the static test table. For each case, it hashes the selected byte range directly with `xfs_da_hashname`, then wraps the same range in `struct xfs_name` and hashes through `xfs_ascii_ci_hashname`. Each mismatch increments an error count. Any error prints a kernel error and returns `-ERANGE`; success returns zero.

## Dependencies
Depends on XFS directory/attribute hash helpers from the directory private headers and common XFS type definitions. Uses init-section annotations so test data can be discarded after initialization.

## Integration Points
Declared by `xfs_dahash_test.h` and intended for XFS module/filesystem initialization self-test plumbing. It protects the directory and attribute lookup hash contract against accidental algorithm changes.

## Risks
Expected values are golden data; changing hash algorithms or casefolding rules requires deliberate regeneration and compatibility review. The random byte source includes arbitrary non-text data, so ASCII case-insensitive behavior is only validated for the helper's byte-level contract.

## Test/Build Signals
Build signals are the presence of hash helper declarations. Runtime success is silent zero return; failure logs `xfs dir/attr hash test failed` with a mismatch count and returns `-ERANGE`.
