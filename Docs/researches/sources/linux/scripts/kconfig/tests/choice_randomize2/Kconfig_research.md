# Research: sources/linux/scripts/kconfig/tests/choice_randomize2/Kconfig

## Purpose
This fixture tests randconfig dependency recalculation when hidden choices and dependent choices interact.

## Important APIs/Data Structures
It defines an always-invisible choice containing `DUMMY`, a visible choice `A`/`B`, symbol `FOO` depending on `A`, and a choice `X` depending on `FOO`.

## Control Flow
Randconfig must ignore the invisible choice, randomize the visible choice, then recalculate `FOO` and dependent choice `X` visibility consistently.

## Dependencies
It depends on choice visibility, symbol dependency propagation, and randconfig shuffle behavior.

## Integration Points
The paired Python test runs multiple seeds and accepts only known-valid generated configs.

## Risks
Shuffling choices without recalculating symbol values can produce stale visibility and invalid output.

## Test/Build Signals
Pass signal is 20 seeded randconfig runs all matching one of the expected configs.
