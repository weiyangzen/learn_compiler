# Research: sources/linux/include/uapi/linux/sched/types.h

## Purpose
`sched/types.h` defines the extensible scheduler attribute structure used by `sched_setattr` and `sched_getattr`. It lets userspace configure policy-specific scheduling parameters in one versioned ABI block.

## Important APIs/Data Structures
`struct sched_attr` includes size, policy, flags, nice value, realtime priority, deadline runtime/deadline/period fields, and utilization clamp minimum/maximum fields. Version macros `SCHED_ATTR_SIZE_VER0` and `SCHED_ATTR_SIZE_VER1` describe the published structure sizes as fields were added.

## Control Flow
Userspace fills `sched_attr.size` to the structure size it understands and calls scheduler attribute syscalls. The kernel checks the size, copies known fields, rejects nonzero unknown extension bytes when required, applies the requested policy/parameters, and can report the kernel-supported size on `sched_getattr`.

## Dependencies
The header depends on Linux fixed-width types. Its meaning is tied to the scheduler policy constants and flags declared in `linux/sched.h`.

## Integration Points
It integrates with realtime scheduling tools, deadline scheduler users, utilization-clamp controllers, container managers, and libc or runtime wrappers around `sched_setattr`.

## Risks
Size negotiation is the main ABI risk. Userspace that hardcodes old sizes can silently miss new fields, while userspace that fails to zero extension fields may be rejected. Deadline fields require careful unit handling and permission checks.

## Test/Build Signals
Signals include compile tests, `sched_setattr`/`sched_getattr` round trips for each published size, utilization clamp tests, deadline policy validation, and 32/64-bit layout checks.

