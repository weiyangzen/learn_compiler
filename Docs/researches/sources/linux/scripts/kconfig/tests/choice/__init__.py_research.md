# Research: sources/linux/scripts/kconfig/tests/choice/__init__.py

## Purpose
This module tests basic choice behavior across interactive and generated configuration modes.

## Important APIs/Data Structures
It defines tests `test_oldask0`, `test_allyes`, `test_allmod`, `test_allno`, and `test_alldef`, all using the shared `conf` fixture and expected output/config files.

## Control Flow
Each test invokes a specific `Conf` runner, asserts success, then checks stdout or generated `.config` content against the mode-specific expected artifact.

## Dependencies
It depends on the local choice `Kconfig`, `tests/conftest.py`, and expected files named in each assertion.

## Integration Points
These tests cover the common `scripts/kconfig/conf` binary paths used by multiple frontend/build targets.

## Risks
Choice output is mode-sensitive; updates to default policy or prompt formatting can affect multiple assertions.

## Test/Build Signals
Pass signal is all five config modes matching their expected artifacts.
