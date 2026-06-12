# Research: sources/llvm-project/libcxx/include/__filesystem/path_iterator.h

## Purpose
This header defines the nested `std::filesystem::path::iterator` used to iterate over path components.

## Important APIs/Data Structures
The iterator stores a stashed `path` element, pointer to the owning path, current string-view entry, and `_ParserState` covering singular, before-begin, root name, root directory, filenames, trailing separator, and end. It exposes bidirectional iterator operations.

## Control Flow
Increment and decrement perform assertions for singular/end/begin misuse, then delegate to exported/out-of-line `__increment` and `__decrement`. Equality compares owning path pointer and current entry address.

## Dependencies
It depends on assertions, config, `path`, and iterator traits.

## Integration Points
`path::begin()` and `path::end()` create these iterators. Lexical operations and user code can traverse root and filename components through this iterator.

## Risks
Iterator equality depends on addresses inside the owning path string, so mutation of the path invalidates iterators. Parser-state transitions are out-of-line and must match path decomposition semantics.

## Test/Build Signals
Tests should cover iteration over empty paths, root names/directories, trailing separators, bidirectional traversal, invalid increment/decrement assertions, and mutation invalidation assumptions.
