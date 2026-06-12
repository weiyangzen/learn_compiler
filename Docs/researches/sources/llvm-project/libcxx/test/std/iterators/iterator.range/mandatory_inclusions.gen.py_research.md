# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.range/mandatory_inclusions.gen.py

## Purpose
- This generator script generates mandatory-inclusion tests for iterator range access functions.
- Source-visible standard contract and comments: `# In addition to being available via inclusion of the <iterator> header,`; `# the function templates in [iterator.range] are available when any of the following`; `struct Container {{`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::size_t`, `std::begin`, `std::end`, `std::cbegin`, `std::cend`, `std::rbegin`, `std::rend`, `std::crbegin`, `std::crend`, `std::data`, `std::size`, `std::empty`, `std::ssize`, `std::reverse_iterator`.
- Local declarations/archetypes: struct `Container`, function `empty`, function `main`.
- Assertion/constraint surface: 0 `static_assert` occurrences, 63 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Python generator data is evaluated to emit mandatory-inclusion test cases rather than compiling this file as a C++ test.
- `main` invokes the test helpers and returns success when all assertions and compile-time checks pass.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<{header}>`, `<cassert>`, `<initializer_list>`.
- Local test support headers: `"test_macros.h"`.
- Python-side dependencies are limited to the modules imported directly by the generator.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Uses `test_macros.h` for dialect gates, libc++ extension checks, or constexpr/static assertion portability.
- Covers free range access functions from `<iterator>` that user containers, arrays, and initializer lists rely on.

## Risks
- The file is narrow by design; nearby standard-library changes should be checked against adjacent tests as well.

## Test/Build Signals
- File suffix classifies it as `generator script`.
- Runtime success requires all 63 `assert` checks to hold when executed.
