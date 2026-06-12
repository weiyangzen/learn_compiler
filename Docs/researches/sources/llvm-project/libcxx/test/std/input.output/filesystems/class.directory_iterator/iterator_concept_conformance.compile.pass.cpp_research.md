# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_iterator/iterator_concept_conformance.compile.pass.cpp

## Purpose
Compile-time check that filesystem directory iterators model the expected C++20 iterator concepts.

## Important APIs/Data Structures
`std::filesystem::directory_iterator`, `std::filesystem::recursive_directory_iterator`, `std::input_iterator`, and negative checks for stronger iterator concepts.

## Control Flow
The file consists of static concept assertions, so successful compilation is the only control flow signal.

## Dependencies
Depends on `<filesystem>` and `<iterator>`, and is enabled only for C++20-or-later configurations with filesystem support.

## Integration Points
Connects the legacy iterator typedefs and operations to the C++20 concepts model used by ranges.

## Risks
Accidentally strengthening or weakening the iterator concept can break generic algorithms or expose unsupported multi-pass semantics.

## Test/Build Signals
Compile pass confirms both directory iterator types satisfy `input_iterator` and not forward-or-stronger concepts.
