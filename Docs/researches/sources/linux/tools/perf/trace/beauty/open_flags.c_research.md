# Research: sources/linux/tools/perf/trace/beauty/open_flags.c

## Purpose
Formats `open`, `openat`, and related file-open flag arguments.

## Important APIs/Data Structures
Provides `open__scnprintf_flags` and `syscall_arg__scnprintf_open_flags`; uses `O_*` constants and masks the mode argument when `O_CREAT` is absent.

## Control Flow
Access mode is handled first, then known `O_*` bits are appended and cleared. `O_SYNC` versus `O_DSYNC` gets special handling. Unknown residual bits print in hex.

## Dependencies
Depends on `<fcntl.h>`, `<sys/stat.h>`, compatibility definitions for flags that may be absent, and perf syscall argument masking.

## Integration Points
Integrated into perf trace open-family syscall formatters and reusable by other beauty code needing open flags.

## Risks
The code forces `O_LARGEFILE` to a Linux value and manually tracks newer flags, so non-Linux host headers or new kernel flags can affect output. `O_TMPFILE` encoding overlaps other bits and needs careful ordering.

## Test/Build Signals
Build signal is compilation across host libc versions. Runtime signal is open flags printed as `O_*` and create mode hidden when ignored.
