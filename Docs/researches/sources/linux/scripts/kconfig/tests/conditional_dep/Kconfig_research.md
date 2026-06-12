# Research: sources/linux/scripts/kconfig/tests/conditional_dep/Kconfig

## Purpose
This fixture validates `depends on ... if ...` conditional dependency semantics.

## Important APIs/Data Structures
It defines `MODULES`, boolean symbols `FOO` and `BAR`, `TEST_BASIC`, `TEST_COMPLEX`, tristate `BAZ`, and `TEST_OPTIONAL`.

## Control Flow
Kconfig parses conditional dependencies and should apply the dependency expression only when the trailing `if` condition is active. The fixture combines simple, compound, and tristate cases.

## Dependencies
It depends on parser support for conditional dependency grammar and expression evaluation across bool/tristate values.

## Integration Points
The paired Python test feeds three existing configs through `oldconfig` and compares exact outputs.

## Risks
Incorrect expression transformation can make symbols too visible, too hidden, or assign the wrong tristate value.

## Test/Build Signals
Pass signal is all three `oldconfig` cases matching expected configs exactly.
