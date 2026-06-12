# Research: sources/llvm-project/libcxx/include/__vector/vector_bool.h

## Purpose
Implements the specialized packed-bit `std::vector<bool, Allocator>`.

## Important APIs/Data Structures
`vector<bool, Allocator>` stores bits in `size_type` storage words; exposes bit iterators, proxy `reference`, `const_reference`, constructors, assignment, capacity/modifier operations, flip, swap, hash support, and internal conversions between bit counts and storage word counts.

## Control Flow
Logical indices map to storage words and bit offsets. Construction and insertion allocate word storage and set bits through proxy iterators. Modifiers shift packed bits rather than objects. Destruction deallocates storage words, and capacity calculations convert between external bit capacity and internal word capacity.

## Dependencies
Uses bit-reference/bit-iterator support, algorithms, allocator traits, iterator concepts, type traits, exception guards, move/forward, and vector forward declarations.

## Integration Points
Specializes public `std::vector<bool>` while sharing non-member vector comparison/erase APIs through compatible iterators. It also integrates with formatter support and hash specialization.

## Risks
Proxy references are the central hazard: address/reference semantics differ from `vector<T>`. Bit shifting, capacity conversion, and allocator rebinding must avoid off-by-one and overflow bugs.

## Test/Build Signals
Signals include dedicated vector<bool> tests for proxy assignment/conversion, iterator categories, insert/erase across word boundaries, flip, hash, allocator behavior, exception safety, constexpr gates, and interaction with algorithms/comparisons.
