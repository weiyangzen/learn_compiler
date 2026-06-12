# Research: sources/linux/net/hsr/Kconfig

## Purpose
Defines configuration options for the HSR/PRP driver and its optional PRP duplicate discard KUnit tests.

## Important APIs/Data Structures
- `config HSR` enables High-availability Seamless Redundancy and Parallel Redundancy Protocol support as tristate.
- `config PRP_DUP_DISCARD_KUNIT_TEST` enables KUnit tests for PRP duplicate discard when HSR is selected.

## Control Flow
Kconfig controls build-time inclusion rather than runtime execution. Selecting `HSR` enables the module/object composition in the HSR Makefile. The nested test option is visible only under `if HSR`, depends on KUnit, and defaults to `KUNIT_ALL_TESTS`.

## Dependencies
- Kconfig infrastructure and `KUNIT`.
- HSR/PRP runtime requires at least two Ethernet interfaces as described in help text.

## Integration Points
- `CONFIG_HSR` drives `obj-$(CONFIG_HSR)` in `sources/linux/net/hsr/Makefile`.
- `CONFIG_PRP_DUP_DISCARD_KUNIT_TEST` drives the PRP KUnit test object in that Makefile.

## Risks
- Help text explicitly frames the implementation as best effort and warns users to test before safety-critical deployment.
- Test option is not production-oriented and should not be confused with runtime protocol validation.

## Test/Build Signals
- Enabling `HSR` should build the HSR object.
- Enabling `PRP_DUP_DISCARD_KUNIT_TEST` with KUnit should build duplicate-discard tests.
