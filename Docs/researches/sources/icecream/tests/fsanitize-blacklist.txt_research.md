# Research: sources/icecream/tests/fsanitize-blacklist.txt

## Purpose
This file defines a sanitizer blacklist entry used to suppress instrumentation for a specific test function.

## Important APIs/Data Structures
- Single rule: `fun:*test_fsanitize_function*`.

## Control Flow
- The file is declarative; compilers or runtimes consume it when passed through the appropriate sanitizer blacklist option.

## Dependencies
- Intended for use with `fsanitize.cpp`.
- Depends on toolchain support for blacklist or ignorelist file syntax.

## Integration Points
- Lets the test harness check whether Icecream forwards sanitizer blacklist configuration correctly.

## Risks
- Blacklist syntax changed in newer Clang/GCC ecosystems toward ignorelists, so compatibility may vary.

## Test/Build Signals
- If the blacklist is honored, the targeted use-after-free in `fsanitize.cpp` should not trigger the sanitizer for that function.
