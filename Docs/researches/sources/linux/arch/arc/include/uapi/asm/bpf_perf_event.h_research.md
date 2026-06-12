# Research: sources/linux/arch/arc/include/uapi/asm/bpf_perf_event.h

## Purpose
Exports the user-visible ARC ABI surface defined by `bpf_perf_event.h`.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
This header is declarative. Compile-time consumers import its constants and structures directly into libc, tools, or kernel-user ABI translation code.

## Dependencies
- Includes: <asm/ptrace.h>

## Integration Points
Integrated as part of the ARC userspace ABI and consumed by both the kernel and userspace toolchains or debuggers.

## Risks
Because this file contributes ABI, even small structure or constant changes can break userspace tools, signal frames, or debuggers.

## Test/Build Signals
Validated indirectly by any object that includes this header.
