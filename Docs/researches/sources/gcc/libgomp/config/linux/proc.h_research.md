# Research: sources/gcc/libgomp/config/linux/proc.h

## Purpose
Declares Linux processor-affinity helpers shared across the platform-specific runtime code.

## Important APIs/Data Structures
- Exports `gomp_cpuset_size`, `gomp_cpusetp`, and `gomp_cpuset_popcount` when `HAVE_PTHREAD_AFFINITY_NP` is enabled.
- Pulls in `cpu_set_t` via `<sched.h>`.

## Control Flow
- No runtime logic; this is a declaration header.

## Dependencies
- Depends on configure-time affinity support and GCC visibility attributes.

## Integration Points
- Used by Linux-specific code that needs to inspect or reuse cached CPU affinity state established in `proc.c`.

## Risks
- Declaration drift against `proc.c` would produce link or visibility bugs.
- Inclusion is conditional, so users must guard affinity-dependent code the same way.

## Test/Build Signals
- Build success with and without `HAVE_PTHREAD_AFFINITY_NP` is the primary signal.
