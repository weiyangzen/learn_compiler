# Research: sources/linux/scripts/kconfig/tests/choice_randomize2/__init__.py

## Purpose
This module guards a historical randconfig regression involving choices whose dependencies can change after shuffling.

## Important APIs/Data Structures
It has a single `test(conf)` loop over 20 seeds and three accepted expected config files.

## Control Flow
For each seed, the test runs `conf.randconfig(seed=i)`, asserts success, and asserts the generated config matches one expected artifact.

## Dependencies
It depends on the local fixture Kconfig, deterministic seed propagation, and expected config outputs.

## Integration Points
It validates the shared Kconfig randconfig path used by automated kernel config generation.

## Risks
The accepted set must be kept in sync with legitimate random output changes; otherwise the test can reject valid new behavior.

## Test/Build Signals
Pass signal is every seeded run matching an expected configuration.
