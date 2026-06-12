# Research: sources/linux/net/9p/error.c

## Purpose
This file maps Plan 9 textual error strings to Linux negative errno values.

## Important APIs/data structures
- `struct errormap` stores a server error string, errno value, string length, and hash node.
- `errmap[]` is the static mapping table for common Unix, fossil, vacfs, and u9fs errors.
- `hash_errmap` is a 32-bucket hash table keyed by `jhash()` of the string bytes.
- `p9_error_init()` preloads the hash table.
- `p9_errstr2errno()` converts a received string to a negative errno.

## Control flow
Module initialization calls `p9_error_init()`, which computes lengths and hashes all static mappings into the hash table. When a non-9P2000.L server returns `RERROR`, `client.c` passes the error string to `p9_errstr2errno()`. The lookup compares length and bytes. Unknown strings are null-terminated in the provided buffer, logged, and converted to `-ESERVERFAULT`.

## Dependencies
The file depends on Linux hash table macros, jhash, errno definitions, module export support, and 9P public headers.

## Integration points
`p9_check_errors()` in `client.c` calls this for legacy and 9P2000.u textual errors. `mod.c` initializes the mapping at module load.

## Risks
Unknown errors mutate the caller-provided buffer at `errstr[len]`, so callers must provide space for a terminator; the protocol string reader does allocate one extra byte. The mapping is static and may not cover all server implementations. Returning zero for “no authentication required” strings means callers treat those cases as non-errors.

## Test/build signals
Tests should cover known string mappings, case-sensitive misses, unknown string logging, zero-valued special strings, and initialization before any client error parsing.
