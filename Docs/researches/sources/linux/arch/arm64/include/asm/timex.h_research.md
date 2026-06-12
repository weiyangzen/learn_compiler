# Research: sources/linux/arch/arm64/include/asm/timex.h

## Purpose
This header selects the arm64 architectural timer counter as the cycle source for timing helpers.

## Important APIs/data structures
The key export is `get_cycles()`, defined as `arch_timer_read_counter()`, followed by inclusion of `asm-generic/timex.h`.

## Control flow
There is no runtime branching. The macro simply binds the generic cycle-counter concept to the current architectural timer.

## Dependencies
It depends on `asm/arch_timer.h` and the generic timex header.

## Integration points
Delay loops and generic timing code that use `get_cycles()` will read the arm64 architected timer through this hook.

## Risks
The choice is straightforward, but any change in timer semantics or frequency handling affects the wider timing subsystem.

## Test/build signals
Validation comes from timing accuracy and stable delay-loop behavior on arm64 systems. There are no local assertions.
