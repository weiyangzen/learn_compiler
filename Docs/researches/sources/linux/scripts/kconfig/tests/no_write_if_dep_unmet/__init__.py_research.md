# Research: sources/linux/scripts/kconfig/tests/no_write_if_dep_unmet/__init__.py

## Purpose
This module tests that hidden choice values are omitted from `.config`.

## Important APIs/Data Structures
It has one `test(conf)` using input config `config`, key input `n`, and expected config.

## Control Flow
The test runs `conf.oldaskconfig('config', 'n')`, asserts success, and checks exact config output.

## Dependencies
It depends on the shared harness and local expected artifacts.

## Integration Points
It validates config writer behavior through the interactive `oldaskconfig` frontend.

## Risks
Exact output comparison can fail if writer comments or ordering change.

## Test/Build Signals
Pass signal is exit 0 and exact expected config match.
