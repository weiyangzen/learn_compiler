# Research: sources/linux/scripts/kconfig/tests/auto_submenu/__init__.py

## Purpose
This test module asserts that Kconfig automatically creates submenus for consecutive symbols that depend on the preceding symbol.

## Important APIs/Data Structures
It exposes one `test(conf)` function using the shared `Conf` fixture and expected file `expected_stdout`.

## Control Flow
The test runs `conf.oldaskconfig()`, expects exit code 0, and checks that the captured stdout contains the expected menu layout.

## Dependencies
It depends on `tests/conftest.py`, the local `Kconfig`, and the expected stdout artifact in the same test directory.

## Integration Points
The test is collected by pytest as a package-level test for the auto-submenu fixture.

## Risks
The assertion is output-format-sensitive; harmless prompt wording changes can require expected output updates.

## Test/Build Signals
Pass signal is `oldaskconfig` success plus `stdout_contains('expected_stdout')`.
