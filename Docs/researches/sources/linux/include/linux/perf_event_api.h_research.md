# Research: sources/linux/include/linux/perf_event_api.h

## Purpose
Provides a minimal include shim that exposes `linux/perf_event.h` through a separate header name.

## Important APIs/Data Structures
This file declares no independent APIs or data structures. Its entire effect is `#include <linux/perf_event.h>`.

## Control Flow
There is no control flow. Inclusion delegates preprocessing and all declarations to `perf_event.h`.

## Dependencies
Directly depends on `linux/perf_event.h` and inherits all of that header's configuration-sensitive dependencies.

## Integration Points
Consumers that include `perf_event_api.h` receive the full perf-event API without naming the larger header directly. This can serve as a stable or transitional include boundary.

## Risks
Because it is only an include shim and lacks its own include guard in this snapshot, repeated inclusion relies on `perf_event.h` guards. Any expectation that this header is a smaller API subset would be incorrect.

## Test/Build Signals
Compile a translation unit that includes `linux/perf_event_api.h` alone and verifies perf types such as `struct perf_event` are visible. No separate runtime test is meaningful.
