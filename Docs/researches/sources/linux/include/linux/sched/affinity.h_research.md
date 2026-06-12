# Research: sources/linux/include/linux/sched/affinity.h

## Purpose
Compatibility forwarding header for scheduler CPU affinity APIs now exposed through `linux/sched.h`.

## Important APIs/Data Structures
No local declarations are defined. Including this file imports `linux/sched.h`, which provides affinity functions such as `set_cpus_allowed_ptr()`, `sched_setaffinity()`, `sched_getaffinity()`, and related task CPU helpers.

## Control Flow
The only control flow is preprocessor inclusion. Compilation flows through this shim into the central scheduler header.

## Dependencies
Depends entirely on `linux/sched.h` and its transitive architecture, cpumask, and task dependencies.

## Integration Points
Keeps older include sites that refer to `linux/sched/affinity.h` building while centralizing the real declarations in `linux/sched.h`.

## Risks
Because it imports the broad scheduler header, it can increase include weight. Any expectation of narrow affinity-only declarations is not met by this shim.

## Test/Build Signals
Build signal is successful compilation of legacy include users and no duplicate declarations. No runtime behavior is introduced by this file.
