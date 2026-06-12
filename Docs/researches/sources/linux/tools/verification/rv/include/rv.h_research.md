# Research: sources/linux/tools/verification/rv/include/rv.h

## Purpose

`rv.h` defines shared RV monitor metadata limits and the stop-check API.

## Important APIs/Data Structures

`MAX_DESCRIPTION`, `MAX_DA_NAME_LEN`, `struct monitor`, and `should_stop()` are the primary definitions.

## Control Flow

Monitor listing fills `struct monitor`; monitor execution loops call `should_stop()` to exit after signal handling.

## Dependencies

It is standalone C preprocessor/type content.

## Integration Points

`src/in_kernel.c`, `src/rv.c`, and `src/trace.c` use it for shared monitor state and termination handling.

## Risks

Fixed name and description buffers require careful bounded copies and can truncate kernel-provided text.

## Test/Build Signals

Build success and graceful Ctrl-C/SIGTERM monitor shutdown validate the shared contract.
