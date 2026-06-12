# Research: sources/linux/tools/perf/trace/beauty/msg_flags.c

## Purpose
Formats socket message flags for send/recv-related syscalls.

## Important APIs/Data Structures
Exposes `SCA_MSG_FLAGS` via `syscall_arg__scnprintf_msg_flags` and enumerates many `MSG_*` constants, with local fallback definitions for newer flags.

## Control Flow
Zero prints as `NONE`. Each recognized bit appends a symbolic token, clears the bit, and any remaining unknown bits are appended as hex.

## Dependencies
Depends on `<sys/socket.h>` and local fallback definitions for constants missing on older build hosts.

## Integration Points
Used by perf trace syscall tables for message flag arguments.

## Risks
Manual flag lists require maintenance as networking adds new `MSG_*` bits. Some constants are protocol or architecture sensitive.

## Test/Build Signals
Build signal is successful compilation on old and new libc headers. Runtime signal is symbolic `MSG_*` combinations with numeric leftovers.
