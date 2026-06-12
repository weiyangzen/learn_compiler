# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/raw-memory-call-on-non-trivial-type.cpp

## Purpose
This C++ test validates `bugprone-raw-memory-call-on-non-trivial-type`, which warns when raw memory functions operate on objects whose construction, destruction, copy, or assignment semantics are non-trivial.

## Important APIs and Data Structures
Important APIs are `std::memset`, `std::memcpy`, `std::memmove`, and related raw memory calls. The file defines trivial and non-trivial classes, including non-trivial default construction, copy behavior, and destructor cases.

## Control Flow
The test applies raw memory calls to different object forms and argument expressions. Bad examples target non-trivial objects and expect undefined-behavior warnings; good examples target trivial objects or intentionally safe byte storage.

## Dependencies
It depends on C++ type-trait information from the compiler and declarations of memory functions.

## Integration Points
It integrates clang-tidy matching of raw memory APIs with semantic triviality queries.

## Risks
Risks include warning on byte buffers, missing non-trivial cases behind aliases or casts, and mishandling non-literal fill values in `memset` diagnostics.

## Test/Build Signals
Signals are expected warnings naming the raw memory call and the relevant non-trivial property, while trivial-type examples remain quiet.
