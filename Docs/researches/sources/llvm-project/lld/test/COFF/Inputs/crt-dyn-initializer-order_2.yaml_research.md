# Research: sources/llvm-project/lld/test/COFF/Inputs/crt-dyn-initializer-order_2.yaml

## Purpose
Defines an AMD64 COFF object with three `.CRT$XCU` initializer fragments for ordering tests.

## Important APIs/Data Structures
Contains three initialized read-only `.CRT$XCU` sections with byte data `10`, `11`, and `12`.

## Control Flow
After `yaml2obj`, linker tests combine it with other initializer objects and check how same-named CRT sections are concatenated.

## Dependencies
Depends on COFF YAML and CRT section ordering rules.

## Integration Points
Complements `crt-dyn-initializer-order_1.yaml` in deterministic initializer layout tests.

## Risks
Any change in byte sequence, section name, or object contribution count changes the expected order signal.

## Test/Build Signals
Signals include YAML conversion and linked `.CRT` content checks.
