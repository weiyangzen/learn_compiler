# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_hash_test.cpp

## Purpose
This unit test verifies stable Murmur2 hash builder outputs used by sanitizer runtime utilities.

## Important APIs/Data Structures
The file uses `MurMur2HashBuilder` for 32-bit hashes and `MurMur2Hash64Builder` for 64-bit hashes. The core API is constructor seeding, repeated `add`, and final `get`.

## Control Flow
Tests compare known seed-only results, then add 123 sequential integers followed by 123 negated integers and compare the resulting hashes to fixed constants.

## Dependencies
It depends only on `sanitizer_hash.h` and GoogleTest.

## Integration Points
Hash builders are reused by sanitizer algorithms that need deterministic compact hashing, including compression and metadata utilities.

## Risks
The tests intentionally pin exact hash constants; any algorithm or integer-width change will fail even if callers only require stable distribution.

## Test/Build Signals
Passing confirms current 32-bit and 64-bit hash builder behavior matches the checked reference values.
