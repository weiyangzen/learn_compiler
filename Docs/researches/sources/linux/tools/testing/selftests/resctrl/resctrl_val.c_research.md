# Research: sources/linux/tools/testing/selftests/resctrl/resctrl_val.c

## Purpose
This file implements the generic resctrl measurement harness for memory bandwidth tests, including iMC PMU discovery, resctrl MBM reads, benchmark forking, signal cleanup, and measurement callbacks.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct membw_read_format`, `struct imc_counter_config`, `UNCORE_IMC`, `READ_FILE_NAME`, `DYN_PMU_PATH`, `SCALE`, `MAX_IMCS`, `MAX_TOKENS`, `CON_MBM_LOCAL_BYTES_PATH`, `read_mem_bw_initialize_perf_event_attr`, `read_mem_bw_ioctl_perf_event_ioc_reset_enable`, `read_mem_bw_ioctl_perf_event_ioc_disable`, `get_read_event_and_umask`, `open_perf_read_event`, ...

## Control Flow
Discovers iMC PMUs, binds the parent benchmark process to a CPU and resctrl group, optionally allocates fill_buf memory, forks the benchmark child, repeatedly calls the test setup callback and measurement callback, kills the child, restores affinity, and handles signals.

## Dependencies
- headers `"resctrl.h"`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.
- manual parsing/path formatting assumes expected sysfs/resctrl file formats and bounded values.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
