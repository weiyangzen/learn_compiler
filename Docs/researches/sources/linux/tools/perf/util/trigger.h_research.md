# Research: sources/linux/tools/perf/util/trigger.h

## Purpose
Defines a tiny state machine for named triggers used by perf workflows.

## Important APIs/Data Structures
- Primary symbols visible in this file: trigger, trigger_is_available(), trigger_is_error(), trigger_on(), trigger_ready(), trigger_hit(), trigger_off(), trigger_error(), trigger_is_ready(), trigger_is_hit().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Triggers move through OFF, READY, HIT, and ERROR states with helper functions enforcing expected transitions.

## Dependencies
- Direct includes observed in the file: "asm/bug.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Included by code that needs lightweight one-shot state tracking without a separate implementation file.

## Risks
BUG_ON enforces state assumptions and can terminate on invalid transitions; availability treats OFF as unavailable.

## Test/Build Signals
- Unit-test transition sequences for ready, hit, off, error, and invalid repeated transitions in debug builds.
- Review build matrix coverage because this file contains preprocessor-gated paths.
