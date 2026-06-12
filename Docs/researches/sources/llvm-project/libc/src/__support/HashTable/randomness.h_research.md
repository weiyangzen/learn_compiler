# Research: sources/llvm-project/libc/src/__support/HashTable/randomness.h

## Purpose
Maintains thread-local hash randomization state and produces new random seeds for hash table instances or reseeding.

## Important APIs/Data Structures
The API is `internal::randomness::next_random_seed()`. State is stored in thread-local `HashState state` and `uint64_t counter`, with `RESEED_PERIOD` set to 1024.

## Control Flow
Every call updates the hash state with the counter and returns `state.finish()`. Every 1024 calls it mixes entropy from stack/state addresses and, when enabled, bytes from Linux `getrandom`, retrying interrupted or transient failures and falling back on ENOSYS.

## Dependencies
It depends on hash/common/attribute/config helpers, and conditionally errno macros plus Linux getrandom syscall wrapper.

## Integration Points
`HashTable::allocate` and growth can use random seeds to initialize `HashState` and reduce collision predictability.

## Risks
Entropy quality depends on build-time `LIBC_HASHTABLE_USE_GETRANDOM`. The getrandom loop continues on non-ENOSYS errors, which could spin under persistent failure modes. Thread-local state must be supported on the target.

## Test/Build Signals
Tests should cover deterministic fallback builds, getrandom-enabled builds with partial reads and ENOSYS, reseed period behavior, and thread-local independence.
