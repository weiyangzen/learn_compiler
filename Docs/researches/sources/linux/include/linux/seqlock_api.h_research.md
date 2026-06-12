# Research: sources/linux/include/linux/seqlock_api.h

## Purpose
This header is a compatibility or layering include that simply exposes the main seqlock API through `linux/seqlock.h`.

## Important APIs/Data Structures
It defines no symbols of its own. All usable APIs and types come from `linux/seqlock.h`.

## Control Flow
There is no local control flow. Including this file is equivalent to including the primary seqlock header.

## Dependencies
The only dependency is `linux/seqlock.h`.

## Integration Points
It integrates source files that include `seqlock_api.h` with the full seqlock and seqcount API while preserving this alternate include name.

## Risks
The risk is mainly maintenance confusion: behavior changes must be made in `seqlock.h`, not here. Any include-cycle or layering concern is inherited from the main seqlock header.

## Test/Build Signals
Build signals are successful compilation of users that include this wrapper. Runtime behavior is entirely determined by `seqlock.h` consumers.
