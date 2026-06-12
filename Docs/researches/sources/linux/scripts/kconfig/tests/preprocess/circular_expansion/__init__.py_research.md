# Research: sources/linux/scripts/kconfig/tests/preprocess/circular_expansion/__init__.py

## Purpose
This module tests circular preprocessor variable detection.

## Important APIs/Data Structures
It has one `test(conf)` and expected stderr artifact.

## Control Flow
The test runs `conf.oldaskconfig()`, asserts nonzero exit, and checks stderr exactly matches the expected recursive variable error.

## Dependencies
It depends on the circular variable fixture and shared runner.

## Integration Points
It validates preprocessing failure propagation through `conf`.

## Risks
Exact error text and line number matching are sensitive to implementation changes.

## Test/Build Signals
Pass signal is failed parse with expected stderr.
