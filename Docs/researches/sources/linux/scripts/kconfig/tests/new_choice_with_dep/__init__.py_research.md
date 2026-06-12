# Research: sources/linux/scripts/kconfig/tests/new_choice_with_dep/__init__.py

## Purpose
This module tests oldconfig prompting for choice values that become visible due to a new dependency.

## Important APIs/Data Structures
It has one `test(conf)` using input config `config`, key input `y`, and expected stdout.

## Control Flow
The test runs `conf.oldconfig('config', 'y')`, asserts success, and checks stdout contains the expected prompt text.

## Dependencies
It depends on the local Kconfig fixture, an input config artifact, and expected stdout.

## Integration Points
It validates an interactive `oldconfig` path that kernel upgrades rely on.

## Risks
Prompt text and ordering are part of the assertion and can change with UI wording.

## Test/Build Signals
Pass signal is exit code 0 and expected stdout content.
