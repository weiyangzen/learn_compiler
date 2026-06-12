# Research: sources/linux/include/linux/time_namespace.h

## Purpose
Declares time namespace state and helpers for offsetting monotonic and boottime clocks per namespace.

## Important APIs/Data Structures
`struct timens_offsets` stores monotonic and boottime offsets. `struct time_namespace` stores user namespace, ucounts, namespace common state, offsets, optional VVAR page, and `frozen_offsets`. APIs include init, get/put, copy/free, fork handling, proc offset display/set, offset add/subtract helpers, host conversion, VDSO commit, and VVAR page lookup.

## Control Flow
Namespace creation copies or rejects time namespace state depending on clone flags and configuration. Offset setters modify proc-visible offsets until frozen. Time read paths add namespace offsets; host conversion subtracts them for timer programming.

## Dependencies
The header depends on scheduler, nsproxy, namespace common infrastructure, error pointers, time64 arithmetic, cleanup helpers, and optional VDSO page support.

## Integration Points
`CLONE_NEWTIME`, procfs namespace files, VDSO time data, fork handling, and clock/timer code use these helpers.

## Risks
Disabled `CONFIG_TIME_NS` rejects `CLONE_NEWTIME` with `-EINVAL` and otherwise returns the old namespace. Offsets freeze after tasks join, so ordering matters. Namespace arithmetic can overflow if offsets are not validated.

## Test/Build Signals
Build with `CONFIG_TIME_NS` and `CONFIG_TIME_NS_VDSO` permutations. Runtime tests should validate clone behavior, proc offset setting, fork commit, VDSO page lookup, monotonic/boottime offset reads, and host timer conversion.
