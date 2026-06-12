# Research: sources/linux/include/linux/mutex_api.h

## Purpose
This header is a compatibility include wrapper for the mutex API. It exists so code including `linux/mutex_api.h` receives the full mutex interface from `linux/mutex.h`.

## Important APIs/Data Structures
- The only effective API is the inclusion of `<linux/mutex.h>`.
- All mutex types, macros, and functions are inherited from that primary header.

## Control Flow
There is no independent control flow. Preprocessing transfers users directly to `linux/mutex.h`, where configuration-specific mutex definitions are selected.

## Dependencies
The sole dependency is `linux/mutex.h`.

## Integration Points
This file supports include-path compatibility for sources that still refer to the older or narrower API header name. It keeps those users aligned with the canonical mutex definitions.

## Risks
Because it has no include guard of its own in this subset, correctness relies on `linux/mutex.h` guarding the actual definitions. Any reader expecting a reduced mutex declaration surface will still get the full mutex header.

## Test/Build Signals
Build coverage is enough: any translation unit including this header should compile exactly as if it included `linux/mutex.h`. There are no separate runtime behaviors to test.
