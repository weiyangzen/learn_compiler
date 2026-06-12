# Research: sources/icecream/tests/fsanitize.cpp

## Purpose
This source intentionally contains a heap use-after-free to test sanitizer flag propagation and blacklist handling through Icecream.

## Important APIs/Data Structures
- `test_fsanitize_function()` allocates an array, frees it, then reads `arr[0]`.
- `main()` invokes the function and returns `0`.

## Control Flow
- Without a blacklist, sanitizer-instrumented execution should report an error when reading freed memory.
- With `fsanitize-blacklist.txt`, the specific function may be excluded and the report suppressed.

## Dependencies
- Sanitizer-enabled compiler/runtime such as AddressSanitizer.
- Optional pairing with `fsanitize-blacklist.txt`.

## Integration Points
- Used by the test harness to check forwarding of `-fsanitize` and blacklist options.

## Risks
- The source contains intentional undefined behavior, so it must only run under a controlled test harness.
- Toolchain differences in blacklist semantics can change expected outcomes.

## Test/Build Signals
- Sanitizer diagnostics are the main runtime signal.
- A clean run with the blacklist applied indicates the exclusion file took effect.
