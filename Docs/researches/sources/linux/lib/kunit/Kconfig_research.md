# Research: sources/linux/lib/kunit/Kconfig

## Purpose
This file defines the Kconfig options controlling KUnit support, KUnit self-tests, example tests, debugfs exposure, default filtering, timeout defaults, and UML PCI support for tests.

## Important APIs and Data Structures
- `menuconfig KUNIT` enables the KUnit framework and selects `GLOB`.
- `KUNIT_DEBUGFS` controls `/sys/kernel/debug/kunit` result and run files.
- `KUNIT_FAULT_TEST`, `KUNIT_TEST`, and `KUNIT_EXAMPLE_TEST` enable framework and example test suites.
- `KUNIT_ALL_TESTS` enables all KUnit tests with satisfied dependencies.
- `KUNIT_DEFAULT_ENABLED`, `KUNIT_AUTORUN_ENABLED`, `KUNIT_DEFAULT_FILTER_GLOB`, `KUNIT_DEFAULT_FILTER`, `KUNIT_DEFAULT_FILTER_ACTION`, and `KUNIT_DEFAULT_TIMEOUT` define runtime defaults.
- `KUNIT_UML_PCI` selects UML PCI support for tests needing PCI.

## Control Flow
The top-level menu enables subordinate options only under `if KUNIT`. Defaults flow from `KUNIT_ALL_TESTS` for test options, from `DEBUG_FS` for debugfs support, and from explicit default values for enable/autorun/timeout settings. Some options constrain builds, such as `KUNIT_FAULT_TEST` excluding UML and depending on `KUNIT_TEST`.

## Dependencies
Kconfig dependencies include `GLOB`, `DEBUG_FS`, `KUNIT_TEST`, `PANIC_ON_OOPS`, `UML`, and `UML_PCI`. The selected symbols influence the KUnit Makefile and runtime module parameters in executor code.

## Integration Points
`executor.c` reads default filter and autorun values via config macros. `Makefile` uses these symbols to include KUnit framework objects and test suites. Test harnesses such as `kunit.py` rely on these options to decide whether tests run at boot and how output is generated.

## Risks
Enabling fault tests can intentionally emit BUG stack traces even when passing. Enabling all tests is not production-oriented and runs boot-time tests in TAP/KTAP format. Setting default filters or autorun defaults can make expected tests silently not run.

## Test/Build Signals
The main signals are visible kernel configuration choices and object inclusion in `sources/linux/lib/kunit/Makefile`. Runtime signals include KUnit boot output, debugfs availability, and whether tests run automatically.
