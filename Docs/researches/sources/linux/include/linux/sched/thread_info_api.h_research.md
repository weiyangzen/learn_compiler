# Research: sources/linux/include/linux/sched/thread_info_api.h

## Purpose
Compatibility forwarding header for thread-info APIs.

## Important APIs/Data Structures
No local declarations. It includes `linux/thread_info.h`, which provides thread flag and current thread-info accessors.

## Control Flow
Only preprocessor forwarding occurs.

## Dependencies
Depends entirely on `linux/thread_info.h` and architecture thread-info definitions.

## Integration Points
Preserves scheduler-namespaced include compatibility for code needing thread-info helpers.

## Risks
No local scheduler-specific contract is provided; users inherit architecture-specific thread-info behavior from the included header.

## Test/Build Signals
Build signal is successful compilation of legacy include sites across architectures/thread-info layouts.
