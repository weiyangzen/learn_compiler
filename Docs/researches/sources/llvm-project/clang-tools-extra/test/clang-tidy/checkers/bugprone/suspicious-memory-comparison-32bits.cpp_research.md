# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-memory-comparison-32bits.cpp

## Purpose
This target-specific fixture tests `bugprone-suspicious-memory-comparison` on an i386 target. It verifies that padding-dependent `memcmp` diagnostics vary correctly on 32-bit layouts.

## Important APIs/Data Structures
The file defines `std::size_t`, `std::memcmp`, and namespaces containing small structs with pointer and scalar members that have different padding properties on 32-bit targets.

## Control Flow
Each namespace has a `test` function that calls `std::memcmp` on object addresses. Expected diagnostics distinguish no-padding and inner-padding structures.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `-- -target i386-unknown-unknown`.

## Integration Points
It connects the checker to target data layout, record layout padding analysis, and `memcmp` call recognition.

## Risks
Target-layout changes or host-dependent assumptions can change whether a struct has padding. This file protects against using only the host/default target when computing layout.

## Test/Build Signals
Passing means diagnostics match the i386 layout expectations for the tested records.
