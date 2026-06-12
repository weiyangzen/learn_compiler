# Research: sources/linux/scripts/kconfig/tests/err_transitional/__init__.py

## Purpose
This module tests that transitional symbols with illegal properties are rejected.

## Important APIs/Data Structures
It exposes one `test(conf)` that checks `olddefconfig()` and `expected_stderr`.

## Control Flow
The test runs `conf.olddefconfig()`, expects return code 1, and asserts stderr contains the expected transitional error report.

## Dependencies
It depends on the invalid transitional fixture and shared test harness.

## Integration Points
It exercises parser finalization through a noninteractive config generation path.

## Risks
The test assumes all invalid cases collapse into expected stderr content; diagnostic wording changes can require fixture updates.

## Test/Build Signals
Pass signal is `olddefconfig` failing with the expected error.
