# Research: sources/linux/tools/tracing/rtla/src/utils.h

## Purpose
`utils.h` declares RTLA utility APIs and shared macros used across command, trace, and test code.

## Important APIs/Data Structures
Important definitions include `MAX_PATH`, nice bounds, `ARRAY_SIZE`, `STRING_LENGTH`, `strncmp_static`, `str_has_prefix()`, `container_of`, `struct sched_attr` fallback, `enum stack_format`, and `enum result`. It declares parsing, scheduling, cgroup, allocation, CPU latency, and idle-state helper functions.

## Control Flow
The header has inline helpers for min/max/sum accumulation and optional libcpupower stubs. When libcpupower support is absent, idle-state functions compile as failing no-op stubs while `have_libcpupower_support()` returns zero.

## Dependencies
It includes standard integer, string, time, scheduler, boolean, and stdlib headers. It assumes callers include or link code that provides `nr_cpus`, logging functions, and the implementations in `utils.c`.

## Integration Points
All RTLA modules use this header for shared constants and parsing/setup APIs. Unit tests include it directly to validate parser helpers without building a full RTLA command.

## Risks
The fallback `struct sched_attr` must remain compatible with kernel syscall expectations. Inline libcpupower stubs make unsupported features compile successfully but fail at runtime, so callers must check return values or `have_libcpupower_support()`.

## Test/Build Signals
Build behavior is controlled by `HAVE_LIBCPUPOWER_SUPPORT` and scheduler ABI macros. The RTLA unit test binary validates representative parsing and conversion APIs exposed here.
