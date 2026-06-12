# Research: sources/linux/scripts/include/hash.h

## Purpose
This header provides lightweight hashing helpers for host-side script utilities without depending on full kernel hash headers.

## Important APIs/Data Structures
`hash_str()` implements a 32-bit FNV-style string hash. `GOLDEN_RATIO_32` and `hash_32()` implement a simple multiplicative integer hash. `hash_ptr()` hashes a pointer by casting it through `unsigned long` to `unsigned int`.

## Control Flow
`hash_str()` iterates over each byte until the terminating NUL. `hash_32()` and `hash_ptr()` are single-expression helpers.

## Dependencies
It has no external includes. It assumes host C integer and pointer casts are acceptable for non-cryptographic table distribution.

## Integration Points
This is available to script host tools that need simple hash keys. In this listed subset, `hashtable.h` provides table mechanics, while individual tools may choose their own key hash.

## Risks
The hashes are not cryptographic and are not collision-resistant. `hash_ptr()` truncates pointer values on wide hosts by design through `unsigned int`, making it suitable only for table distribution.

## Test/Build Signals
Signals are successful host compilation and acceptable hash-table distribution in consuming tools.
