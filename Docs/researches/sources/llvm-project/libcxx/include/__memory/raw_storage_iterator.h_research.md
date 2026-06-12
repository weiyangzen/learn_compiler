# Research: sources/llvm-project/libcxx/include/__memory/raw_storage_iterator.h

## Purpose
Provides deprecated `std::raw_storage_iterator` for constructing values into uninitialized storage through output-iterator syntax.

## Important APIs/Data Structures
`raw_storage_iterator<_OutputIterator, _Tp>` stores an output iterator and defines output-iterator typedefs, assignment from lvalue/rvalue elements, dereference, and increment operations.

## Control Flow
Assignment placement-news a `_Tp` at the address referenced by the current iterator. Increment advances the wrapped iterator; dereference returns `*this`.

## Dependencies
Uses iterator traits, `addressof`, move utilities, and standard-version gates for removed/deprecated availability.

## Integration Points
Legacy memory algorithms and user code may include it through `<memory>` in older or opt-in modes.

## Risks
The iterator is deprecated and removed in newer standards unless explicitly enabled. It assumes the output iterator refers to suitably aligned raw storage.

## Test/Build Signals
Cover deprecated availability, opt-in removed support, lvalue/rvalue assignment, construction counts, and iterator category behavior.
