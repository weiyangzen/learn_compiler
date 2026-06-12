# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/options.h

## Purpose
`options.h` defines the compact runtime option bitset used by Scudo allocator hot paths.

## Important APIs/data structures
`OptionBit` enumerates option bits for null returns, fill mode, deallocation mismatch checks, stack tracking, odd/even tags, memory tagging, and large-allocation slack. `Options` wraps a `u32` snapshot with `get` and `getFillContentsMode`. `AtomicOptions` stores an atomic `u32` and provides `load`, `set`, `clear`, and `setFillContentsMode`.

## Control flow
Allocator initialization sets bits from parsed flags. Allocation/deallocation hot paths load a snapshot with relaxed atomics and branch on the resulting `Options`. Fill mode occupies two bits beginning at `FillContents0of2`.

## Dependencies
It includes `atomic_helpers.h`, `common.h`, and `memtag.h`.

## Integration points
`combined.h`, `primary32.h`, and secondary allocator paths use options for behavior toggles. `useMemoryTagging<Config>` combines config support with the runtime bit.

## Risks
Bit ordering is part of the implicit encoding. Concurrent updates use relaxed atomics, so options are eventually observed without synchronization guarantees beyond atomicity. Fill-mode updates require compare-exchange to avoid clobbering other bits.

## Test/build signals
Tests should cover setting/clearing individual bits, fill-mode transitions, allocator flag propagation, and memory-tagging enable/disable behavior.
