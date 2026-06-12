# Research: sources/llvm-project/libcxx/include/__algorithm/generate_n.h

## Purpose

`generate_n.h` implements counted generation for output iterators and returns the iterator after the generated sequence.

## Important APIs/Data Structures

`__generate_n` delegates to `__for_each_n` with an assignment lambda; `generate_n` moves the output iterator into the helper. Visible declarations/signals in this header include `_OutputIterator`, `_Size`, `_Generator`, `__generate_n`, `__for_each_n`, `move`, `__gen`, `generate_n`.

## Control Flow

For the converted count, it assigns `gen()` into each dereferenced iterator slot and propagates the final iterator from `__for_each_n`.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/for_each_n.h` and support headers `__config`, `__functional/identity.h`, `__utility/forward.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It is a counted algorithm layered on the shared counted traversal machinery.

## Risks

Negative counts and output proxy references rely on `__for_each_n` and forwarded reference assignment behavior.

## Test/Build Signals

Tests should verify zero/negative counts, final iterator position, generator call count, move-only output iterators, and macro hygiene.
