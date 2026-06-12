# Research: sources/linux/lib/tests/test_hash.c

## Purpose
This KUnit suite validates integer and string hash helpers by checking result ranges, generic versus architecture-specific implementations, string length reporting, and bit coverage.

## Important APIs/Data Structures
It tests `full_name_hash()`, `hashlen_string()`, `hashlen_len()`, `hashlen_hash()`, `__hash_32()`, `__hash_32_generic()`, `hash_32()`, `hash_64()`, and `hash_64_generic()`. `struct test_hash_params` carries a 64-bit rolling value, low 32-bit input, architecture/generic results, and accumulated OR coverage arrays.

## Control Flow
`fill_buf()` builds a deterministic 256-byte nonzero string using `xorshift()` and `mod255()`. `test_string_or()` hashes every non-empty substring and verifies the OR of results covers all 32 bits. `test_hash_or()` compares `hashlen_string()` against `full_name_hash()` for all substrings, folds hash outputs into a 64-bit rolling input, and calls `test_int_hash()` for every substring. Integer tests verify each k-bit hash is within the expected mask and accumulates all bits across the workload.

## Dependencies
The file depends on KUnit, `linux/hash.h`, `linux/stringhash.h`, architecture macros such as `HAVE_ARCH__HASH_32` and `HAVE_ARCH_HASH_64`, and module infrastructure.

## Integration Points
It registers the `hash` suite through `kunit_test_suite()`. It exercises inline hash code compiled into the module as well as exported string hash logic.

## Risks
The nested substring loops are intentionally broad and cubic-ish for the selected size, so increasing `SIZE` would be expensive. Architecture-specific hash implementations must match generic behavior only when the corresponding macro says they should.

## Test/Build Signals
Passing tests show string hashes agree on both hash and length, integer hash outputs respect requested widths, and the generated workload exercises every output bit.
