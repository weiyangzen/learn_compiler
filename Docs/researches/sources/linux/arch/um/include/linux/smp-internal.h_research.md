# Research: sources/linux/arch/um/include/linux/smp-internal.h

## Purpose
- Adds a UML-specific Linux header surface for `smp-internal.h`, exposing small architecture hooks to otherwise generic subsystems.

## Important APIs/Data Structures
- Primary callable surface includes `prefill_possible_map`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `prefill_possible_map`, with all execution happening in the including compilation unit.

## Dependencies
- Dependencies are minimal and mostly compile-time.

## Integration Points
- Integration is mostly via normal inclusion and direct callers.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
