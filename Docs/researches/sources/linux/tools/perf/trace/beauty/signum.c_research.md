# Research: sources/linux/tools/perf/trace/beauty/signum.c

## Purpose
Formats signal numbers and signal masks for perf trace.

## Important APIs/Data Structures
Uses signal-name tables and syscall argument helpers to render common `SIG*` values while preserving numeric fallback.

## Control Flow
The formatter maps known signal numbers to names, optionally with prefixes, and handles unknown or realtime values numerically according to the local signal table logic.

## Dependencies
Depends on system signal constants and perf beauty string formatting helpers.

## Integration Points
Integrated into perf trace signal-related syscalls such as kill, tgkill, rt_sigaction, and wait paths.

## Risks
Signal numbering can vary across architectures, so host and target assumptions matter. Realtime signal display may be less descriptive than fixed standard signals.

## Test/Build Signals
Build signal is compilation with host signal headers. Runtime signal is `SIGINT`, `SIGTERM`, and similar output instead of raw integers.
