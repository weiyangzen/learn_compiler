# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.rec.dir.itr/range_concept_conformance.compile.pass.cpp

## Purpose
Compile-time check that `std::filesystem::recursive_directory_iterator` models expected C++20 range concepts.

## Important APIs/Data Structures
`recursive_directory_iterator`, `std::ranges::range`, `borrowed_range`, `enable_borrowed_range`, and negative checks for stronger range categories.

## Control Flow
The test uses static assertions only; successful compilation validates the range concept matrix.

## Dependencies
Depends on `<filesystem>`, `<concepts>`, and `<ranges>`; skipped for C++17 and older and no-filesystem builds.

## Integration Points
Ensures recursive directory traversal can be used as a borrowed input range in C++20 ranges code.

## Risks
Wrong concept conformance can expose unsupported multipass behavior or create dangling assumptions.

## Test/Build Signals
Compile-pass success confirms the intended range traits.
