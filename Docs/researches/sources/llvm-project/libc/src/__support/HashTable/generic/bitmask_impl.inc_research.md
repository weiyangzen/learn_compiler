# Research: sources/llvm-project/libc/src/__support/HashTable/generic/bitmask_impl.inc

## Purpose
Implements the portable hash table control-byte group operations using integer word arithmetic.

## Important APIs/Data Structures
It defines backend `bitmask_t`, `repeat_byte`, `BitMask`, `IteratableBitMask`, and `Group`. `Group` stores a word of control bytes and provides `load`, `load_aligned`, `match_byte`, `mask_available`, and `occupied`.

## Control Flow
`match_byte` uses XOR, subtract-one, bit masks, and endian normalization to detect byte lanes equal to the target byte. `mask_available` returns lanes whose high bit is set, and `occupied` inverts availability within the group mask.

## Dependencies
It depends on bit helpers, common macros, endian conversion, and config macros.

## Integration Points
This is the default backend included by `bitmask.h` and consumed by `HashTable` probing.

## Risks
The match-byte trick can have false positives for some occupied control bytes; `table.h` relies on full key comparison to reject them. Endianness conversion is required for consistent lane indexing. GPU uses 32-bit `bitmask_t` despite 64-bit pointer size.

## Test/Build Signals
Tests should validate lane order on little and big endian targets, false-positive-safe lookup behavior, GPU word width, aligned and unaligned loads, and available/occupied mask consistency.
