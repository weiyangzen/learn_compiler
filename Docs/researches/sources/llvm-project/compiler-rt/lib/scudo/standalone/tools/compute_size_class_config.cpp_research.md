# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tools/compute_size_class_config.cpp

## Purpose
Implements a standalone profile-driven tool for deriving Scudo size-class configuration constants from allocation count profiles.

## Important APIs/Data Structures
`Alloc`, `measureWastage`, `readAllocs`, `log2Floor`, and `main` form the tool API; output is a `MySizeClassConfig` C++ struct with class array and log constants.

## Control Flow
The tool parses options, reads XML-like `<malloc version="scudo-1">` profiles, greedily adds classes that minimize capped wastage, sorts them, derives min/mid/max logs, and prints a config snippet.

## Dependencies
Uses C stdio/errno/string parsing plus C++ `std::vector` and `std::sort`; it is otherwise independent of allocator runtime code.

## Integration Points
Feeds Scudo allocator tuning work: generated constants can be copied into a size-class config after evaluating real allocation profiles.

## Risks
Input parsing is strict and limited; `atoi` accepts malformed numeric tails; the greedy search can find local rather than global optima; class feasibility depends on `numBits` and header-size assumptions.

## Test/Build Signals
Build signal is a host C++ tool compile. Test signal is deterministic output for known profiles and failure on invalid header or missing profile input.
