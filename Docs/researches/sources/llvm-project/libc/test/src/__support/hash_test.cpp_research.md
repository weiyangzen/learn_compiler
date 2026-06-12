# Research: sources/llvm-project/libc/test/src/__support/hash_test.cpp

## Purpose
This file tests libc's internal `HashState` for alignment independence, avalanche behavior, and basic distribution of low and high hash bits.

## Important APIs/Data Structures
The main API is `LIBC_NAMESPACE::internal::HashState`, specifically construction with a seed, `update(data, size)`, and `finish()`. `AlignedMemory<T>` allocates aligned storage with selectable offset to test unaligned inputs. The tests use fixed size and byte-value arrays plus libc `rand`/`srand`.

## Control Flow
`SanityCheck` hashes buffers of several sizes and fill bytes at offsets from 0 to 63 and requires identical hashes. `Avalanche` flips each bit in each input byte and requires at least 13 changed bits in the 64-bit hash. `UniformLSB` hashes random arrays and bins by `hash % sz`; `UniformMSB` hashes sequential integers and bins by the top seven bits.

## Dependencies
It depends on `CPP/new.h`, `alloc-checker`, `hash.h`, libc `rand`, `srand`, `memset`, and the unit test framework.

## Integration Points
`HashState` feeds the internal hash table implementation and other support hashing needs. The high-bit distribution test is explicitly tied to top bits used as secondary keys in the hash table.

## Risks
Distribution thresholds are statistical but deterministic due to fixed seeds or deterministic inputs; changes in hash algorithm may require recalibrating thresholds. `AlignedMemory` uses manual pointer offsetting and deallocation math, so allocator alignment assumptions matter.

## Test/Build Signals
Passing indicates hash results are stable across input alignment, sensitive to bit changes, and distribute selected low/high bits within expected rough bounds.
