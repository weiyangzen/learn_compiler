# Research: sources/llvm-project/lld/test/COFF/Inputs/crt-dyn-initializer-order_1.yaml

## Purpose
Defines an AMD64 COFF object with two `.CRT$XCU` initializer fragments to test CRT initializer ordering.

## Important APIs/Data Structures
Contains two initialized read-only `.CRT$XCU` sections with single-byte data `55` and `70`.

## Control Flow
`yaml2obj` emits section fragments; linker tests merge `.CRT$XCU` contributions from multiple objects and inspect byte order.

## Dependencies
Depends on COFF YAML and MSVC CRT section naming conventions.

## Integration Points
Used with the second initializer fixture to validate stable object/section ordering.

## Risks
Section names and contribution order are the point of the test; changing data bytes or order invalidates expected output.

## Test/Build Signals
Signals are YAML conversion and final section-content checks.
