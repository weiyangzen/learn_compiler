# Research: sources/linux/arch/powerpc/include/asm/context_tracking.h

## Purpose
Defines the assembly branch target used when exception or entry code needs to schedule from user context under context tracking.

## Important APIs/data structures
The only public symbol is the `SCHEDULE_USER` macro, which expands to `bl schedule_user` when `CONFIG_CONTEXT_TRACKING_USER` is enabled and otherwise to `bl schedule`.

## Control flow
Assembly code includes this header and emits `SCHEDULE_USER` at scheduling points. The preprocessor selects the tracking-aware or plain scheduler branch target at build time.

## Dependencies
Depends only on `CONFIG_CONTEXT_TRACKING_USER`.

## Integration points
Used by low-level assembly entry/exit code that cannot cheaply encode the decision itself.

## Risks
The contract is purely symbolic: if the caller assumes side effects specific to `schedule_user()` while the config is off, behavior changes across builds.

## Test/build signals
Relevant signals are successful assembly in both config modes and correct scheduler/context-tracking hooks during user/kernel transitions.
