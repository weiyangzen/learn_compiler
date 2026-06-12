# Research: sources/linux/tools/testing/selftests/livepatch/functions.sh

## Purpose
Shared shell harness for livepatch selftests: setup, cleanup, module loading, livepatch transitions, sysfs checks, ftrace setup, and dmesg result verification.

## Important APIs/Data Structures
Defines sysfs paths (`SYSFS_KLP_DIR`, tracing, debug, kprobes), retry constants, `setup_config`, `load_mod`, `load_lp`, `disable_lp`, `unload_mod`, `check_result`, `check_sysfs_*`, `trace_function`, and `check_traced_functions`.

## Control Flow
`setup_config()` enforces root/kbuild prerequisites, snapshots mutable kernel config, enables livepatch dynamic debug and ftrace, and installs cleanup traps. Test scripts call load/unload helpers, then `check_result()` compares filtered dmesg output since a canary timestamp against exact expected text.

## Dependencies
Depends on root privileges, `/dev/kmsg`, `dmesg`, `sysctl`, `modinfo`, `insmod`, `rmmod`, livepatch sysfs, dynamic debug, tracing, kprobes, and kbuild module output.

## Integration Points
Sourced by every listed livepatch test script.

## Risks
Exact dmesg comparison is sensitive to message order and extra logs. Cleanup must restore ftrace/kprobe/tracing/dynamic-debug state to avoid contaminating later tests.

## Test/Build Signals
A passing test prints `ok` from `check_result`; failures call `die()` and exit nonzero, while environment gaps exit with kselftest skip code `4`.
