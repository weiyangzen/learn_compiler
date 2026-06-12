# Research: sources/icecream/tests/includes-without.cpp

## Purpose
This fixture tests forced-include handling. It intentionally omits a direct include of `includes.h` but still references `std::cout`, expecting the compiler to receive `-include includes.h`.

## Important APIs/Data Structures
- Function `f()` uses `std::cout << std::endl`.
- Comment documents that `includes.h` will be injected externally.

## Control Flow
- The file only compiles successfully if the surrounding compile command force-includes `includes.h`.

## Dependencies
- `includes.h` for `<iostream>`.
- `<stdio.h>` is included but does not provide the used symbols.

## Integration Points
- Complements `includes.cpp`, which performs the same operation with an explicit include.

## Risks
- If include-rewrite or forced-include forwarding breaks, this file fails to compile immediately.

## Test/Build Signals
- Successful compilation demonstrates that externally supplied `-include` semantics survived the Icecream path.
