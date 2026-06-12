# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_vector_test.cpp

## Purpose
This test validates the sanitizer internal vector container.

## Important APIs/Data Structures
It uses `InternalMmapVector<T>` or the vector type exposed by `sanitizer_vector.h`, checking `push_back`, indexing, `size`, `resize`, and stride/storage behavior.

## Control Flow
Basic tests append values and verify order, a stride test checks element spacing or index behavior for repeated values, and resize-reduction verifies shrinking updates size without corrupting retained entries.

## Dependencies
The file depends on `sanitizer_vector.h` and GoogleTest.

## Integration Points
Sanitizer vectors are used for runtime metadata collections where allocation must go through sanitizer-controlled mmap allocators.

## Risks
The tests are narrow and single-threaded. They catch basic storage regressions but not all iterator, growth, or allocator edge cases.

## Test/Build Signals
Passing indicates the internal vector supports basic append, indexing, stride, and shrink operations required by sanitizer_common tests.
