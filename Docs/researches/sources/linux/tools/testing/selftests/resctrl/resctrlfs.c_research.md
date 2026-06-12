# Research: sources/linux/tools/testing/selftests/resctrl/resctrlfs.c

## Purpose
This file implements resctrl filesystem and sysfs helpers for mounting, domain/cache discovery, SNC checks, schemata updates, group creation, feature probing, affinity, dmesg filtering, and perf_event_open wrapping.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CORE_SIBLINGS_PATH`, `find_resctrl_mount`, `mount_resctrlfs`, `umount_resctrlfs`, `get_cache_level`, `get_resource_cache_level`, `get_domain_id`, `count_sys_bitmap_bits`, `cpus_offline_empty`, `snc_nodes_per_l3_cache`, `get_cache_size`, `get_bit_mask`, `resource_info_unsigned_get`.

## Control Flow
Provides utility-style control flow for probing mountinfo/sysfs/resctrl info files, computing masks and domains, creating control/monitor groups, writing schemata/tasks files, filtering dmesg, and restoring affinity.

## Dependencies
- headers `<fcntl.h>`, `<limits.h>`, `"resctrl.h"`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.
- manual parsing/path formatting assumes expected sysfs/resctrl file formats and bounded values.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
