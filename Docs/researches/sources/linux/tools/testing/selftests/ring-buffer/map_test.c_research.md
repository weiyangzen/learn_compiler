# Research: sources/linux/tools/testing/selftests/ring-buffer/map_test.c

## Purpose
This file tests tracefs ring-buffer mmap support, including metadata-page mapping, data-buffer mmap bounds, snapshot exclusion, and root/tracefs setup handling.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct tracefs_cpu_map_desc`, `TRACEFS_ROOT`, `tracefs_write_int`, `tracefs_write`, `__tracefs_write`, `__tracefs_write_int`, `tracefs_reset`, `tracefs_cpu_map`, `tracefs_cpu_unmap`.

## Control Flow
Uses kselftest fixtures to set up tracefs, reset tracing, set buffer sizes, map per-CPU trace_pipe_raw metadata, pin the process to that CPU, run metadata/data mmap assertions, and separately verify snapshot and mmap exclusion rules.

## Dependencies
- headers `<fcntl.h>`, `<sched.h>`, `<stdbool.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<linux/trace_mmap.h>`, `<sys/mman.h>`, `<sys/ioctl.h>`, `"../user_events/user_events_selftests.h"`.
- tracefs, `linux/trace_mmap.h`, and user_events tracefs setup helpers.

## Integration Points
- tracefs per-CPU `trace_pipe_raw`, trace mmap UAPI, snapshot triggers, and kselftest fixtures.

## Risks
- requires root and tracefs support; global tracefs state and snapshot triggers can conflict with other tracing users.
- manual parsing/path formatting assumes expected sysfs/resctrl file formats and bounded values.

## Test/Build Signals
- kselftest cases/fixtures: `map/meta_page_check`, `map/data_mmap`, `snapshot/excludes_map`, `snapshot/excluded_by_map`, `map`, `snapshot`, `map/subbuf_size_4k`, `map/subbuf_size_8k`.
- built as `map_test`; assertions in kselftest harness validate mmap metadata/data and snapshot exclusion.
