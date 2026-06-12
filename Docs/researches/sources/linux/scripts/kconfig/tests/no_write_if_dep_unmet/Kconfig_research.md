# Research: sources/linux/scripts/kconfig/tests/no_write_if_dep_unmet/Kconfig

## Purpose
This fixture checks that choice values with unmet dependencies are not written to `.config`.

## Important APIs/Data Structures
It defines boolean `A` and a choice depending on `A` with boolean members `CHOICE_B` and `CHOICE_C`.

## Control Flow
When `A` is disabled, the choice is invisible. The config writer should not emit disabled entries for choice values whose dependency is unmet.

## Dependencies
It depends on choice value calculation, symbol write eligibility, and config writer behavior.

## Integration Points
The paired test runs `oldaskconfig` with an input config and answer stream.

## Risks
Choice symbols use specialized calculation; regressions can incorrectly set `SYMBOL_WRITE` for hidden choice members.

## Test/Build Signals
Pass signal is generated config matching expected output exactly.
