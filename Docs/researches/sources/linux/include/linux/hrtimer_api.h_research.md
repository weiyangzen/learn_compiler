# Research: sources/linux/include/linux/hrtimer_api.h

## Purpose
This compatibility-style header simply includes `linux/hrtimer.h`, making the hrtimer API available through a split header name.

## Important APIs/Data Structures
It introduces no independent APIs or structures; all visible symbols come from `hrtimer.h`, including `struct hrtimer`, timer modes, setup/start/cancel helpers, and sleep APIs.

## Control Flow
No control flow exists in this file. Including it delegates preprocessing to `linux/hrtimer.h`.

## Dependencies
Its only dependency is `linux/hrtimer.h` and whatever that header includes.

## Integration Points
Code that wants an API-focused include path can include this file while still receiving the full hrtimer public interface.

## Risks
Because it is a wrapper, any include-cycle or dependency issue is inherited from `hrtimer.h`. If future header splitting becomes stricter, this file must continue to expose the expected API set.

## Test/Build Signals
Compilation of files including `linux/hrtimer_api.h` is the main signal. A simple include test should verify that hrtimer declarations remain visible through this wrapper.
