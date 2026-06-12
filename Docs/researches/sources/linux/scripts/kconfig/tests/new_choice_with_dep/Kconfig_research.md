# Research: sources/linux/scripts/kconfig/tests/new_choice_with_dep/Kconfig

## Purpose
This fixture validates prompting for new choice values when a newly added dependency makes them visible.

## Important APIs/Data Structures
It defines new boolean `A`, one choice depending on `A` with members `CHOICE_B` and `CHOICE_C`, and a second choice with `CHOICE_D`, `CHOICE_E`, and dependent `CHOICE_F`.

## Control Flow
When oldconfig enables `A`, the first choice becomes visible and new choice members should be presented as new prompts. The second choice tests a new dependent member inside an otherwise visible choice.

## Dependencies
It depends on oldconfig prompting, choice visibility, dependency evaluation, and `(NEW)` detection.

## Integration Points
The paired test feeds an existing config and simulated input to `oldconfig`.

## Risks
If choice members are marked as already handled too early, users may not be prompted for newly visible options.

## Test/Build Signals
Pass signal is successful `oldconfig` and stdout containing the expected prompt sequence.
