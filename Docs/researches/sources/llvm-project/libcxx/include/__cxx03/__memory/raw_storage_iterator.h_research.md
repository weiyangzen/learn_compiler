# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/raw_storage_iterator.h

## Purpose
Provides the deprecated `std::raw_storage_iterator`, an output iterator that constructs objects into uninitialized storage.

## Important APIs/Data Structures
`raw_storage_iterator<OutputIterator, T>` exposes output-iterator typedefs, constructor from an output iterator, `operator*`, `operator=`, pre/post increment, and `base()`.

## Control Flow
Assignment constructs a `T` object at the current raw storage location using placement new, then increment operations advance the wrapped output iterator. Dereference returns the iterator object itself as required for output iterators.

## Dependencies
Depends on libc++ configuration, iterator category support, placement construction utilities, and addressof/voidification helpers.

## Integration Points
Kept for legacy algorithms that write into raw storage through iterator syntax, though modern libc++ internals prefer explicit uninitialized algorithms.

## Risks
The target iterator must point to suitably aligned uninitialized storage, and users must later destroy constructed objects. It is deprecated because iterator syntax hides lifetime management hazards.

## Test/Build Signals
Build signals are availability in compatibility modes. Test signals include constructing into raw buffers, increment/base behavior, copy and move assignment forms where supported, and deprecation/removal gating.
