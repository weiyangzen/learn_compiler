# Research: sources/linux/scripts/kconfig/tests/choice_randomize/Kconfig

## Purpose
This fixture checks randomization of dependent choices where the visibility of one choice depends on a member of another.

## Important APIs/Data Structures
It defines choice `A`/`B` and a second choice `X`/`Y` with `depends on B`.

## Control Flow
During `randconfig`, selecting `B` makes the second choice visible; selecting `A` hides it. Repeated seeded runs should cover all valid configurations.

## Dependencies
It depends on choice value calculation, dependency visibility, and randconfig randomization.

## Integration Points
The paired Python test loops over seeds and accepts three expected config patterns.

## Risks
If choice randomization does not recalculate dependent visibility after choosing `A` or `B`, invalid or missing patterns can result.

## Test/Build Signals
Pass signal is seeing all three expected configurations within 100 seeded randconfig attempts.
