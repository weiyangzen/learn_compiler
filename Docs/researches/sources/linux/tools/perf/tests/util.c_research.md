# Research: sources/linux/tools/perf/tests/util.c

## Purpose
This file implements the `util` perf test suite for two utility areas: character replacement through `strreplace_chars()` and BLAKE2s hashing through perf's local `util/blake2s` implementation.

## Important APIs/data structures
`test_strreplace()` wraps `strreplace_chars()` and verifies the allocated replacement string. `test_blake2s()` uses `struct blake2s_ctx`, `blake2s_init()`, `blake2s_update()`, and `blake2s_final()` with a fixed 20-byte digest size. Constants `MAX_DATA_LEN` and `HASH_LEN` define the coverage window and digest length.

## Control flow
`test__util()` first checks several replacement cases, including empty input, no match, single replacement, repeated replacement, and long replacement text. It then calls `test_blake2s()`. The BLAKE2s test fills deterministic input bytes, hashes every prefix length from 0 through 512 bytes, verifies single-update and two-update hashes match, feeds each digest into an outer hash, and finally compares that aggregate digest with a known Python-generated value.

## Dependencies
The file depends on perf utility headers, BLAKE2s implementation, `string2.h` for `strreplace_chars()`, and normal allocation/free semantics. The expected digest is tied to Python `hashlib.blake2s(digest_size=20)` behavior.

## Integration points
`DEFINE_SUITE("util", util)` registers the suite. This test protects utility routines that are reused by unrelated perf components, especially build ID hashing and string manipulation paths.

## Risks
`test_strreplace()` assumes `strreplace_chars()` never returns `NULL`; an allocation failure would lead to undefined behavior in `strcmp()`. BLAKE2s coverage is deterministic but limited to unkeyed 20-byte digests and prefix sizes up to 512 bytes.

## Test/build signals
Passing runtime confirms replacement output and BLAKE2s incremental-update consistency. Build success confirms the local BLAKE2s API and `string2.h` helpers remain compatible with perf tests.
