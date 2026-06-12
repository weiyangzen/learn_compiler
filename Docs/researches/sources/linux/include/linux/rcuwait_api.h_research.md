# Research: sources/linux/include/linux/rcuwait_api.h

## Purpose
This file is a thin API forwarding header that includes `linux/rcuwait.h`. It preserves an include path for code that wants the rcuwait API through an `_api`-suffixed header.

## Important APIs/Data Structures
It directly re-exports the `rcuwait` API from `rcuwait.h`, including `rcuwait_init()`, `rcuwait_active()`, `prepare_to_rcuwait()`, `finish_rcuwait()`, `rcuwait_wake_up()`, and the wait-event macros.

## Control Flow
There is no local control flow. Preprocessing enters this header and immediately includes `linux/rcuwait.h`; all behavior is defined there.

## Dependencies
The only direct dependency is `linux/rcuwait.h`. All scheduler, RCU, and signal dependencies are inherited from that header.

## Integration Points
The file integrates with source code that includes `linux/rcuwait_api.h` rather than `linux/rcuwait.h`, likely for API layering or generated include compatibility.

## Risks
Because it adds no include guard of its own, it relies on `rcuwait.h` guarding repeated inclusion. Any divergence between the `_api` header and the canonical header would be confusing, but currently there is no duplicate surface.

## Test/Build Signals
The useful build signal is that users including this path compile exactly as if they included `linux/rcuwait.h`. There are no independent runtime signals.
