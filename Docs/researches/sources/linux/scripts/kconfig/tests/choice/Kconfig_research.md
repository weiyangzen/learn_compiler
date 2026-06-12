# Research: sources/linux/scripts/kconfig/tests/choice/Kconfig

## Purpose
This fixture defines a minimal boolean choice with a default selection.

## Important APIs/Data Structures
It has an anonymous `choice` with prompt `boolean choice`, default `BOOL_CHOICE1`, and boolean members `BOOL_CHOICE0` and `BOOL_CHOICE1`.

## Control Flow
The choice is parsed, finalized, and evaluated under several config generation modes. The default should select the second member unless a mode overrides choice behavior.

## Dependencies
It depends on Kconfig choice parsing, default property handling, and config mode generators.

## Integration Points
The paired Python tests run `oldaskconfig`, `allyesconfig`, `allmodconfig`, `allnoconfig`, and `alldefconfig` against this fixture.

## Risks
Choice members must remain boolean with prompts; parser sanity checks reject other forms. Mode-specific behavior can regress if choice default priority changes.

## Test/Build Signals
Pass signals are expected stdout/config outputs for all covered config modes.
