# Research: sources/linux/scripts/kconfig/tests/preprocess/variable/__init__.py

## Purpose
This module tests variable and user-defined function semantics in the preprocessor.

## Important APIs/Data Structures
It has one `test(conf)` comparing stderr to `expected_stderr`.

## Control Flow
The test runs `conf.oldaskconfig()`, expects exit 0, and checks exact stderr match.

## Dependencies
It depends on the local variable fixture and shared harness.

## Integration Points
It validates preprocessor behavior through a normal Kconfig parse.

## Risks
Exact output matching is sensitive to warning line numbers and expansion whitespace.

## Test/Build Signals
Pass signal is exit 0 and expected stderr.
