# Research: sources/linux/tools/testing/selftests/ublk/test_generic_12.sh

## Purpose
This shell test checks that imbalanced I/O submission is distributed across per-I/O daemon threads.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires bpftrace and fio, adds a null target with four queues, depth 16, six threads, and `--per_io_tasks`, traces I/O counts per thread, runs CPU-pinned fio from one CPU, and checks that all six threads handled I/O.

## Dependencies
`test_common.sh`, `bpftrace`, `fio`, trace script `trace/count_ios_per_tid.bt`, root, per-I/O task support, and task CPU affinity.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The test is sensitive to bpftrace availability and trace output format. It only checks every thread saw some I/O, not even distribution.

## Test/Build Signals
Pass requires fio success and exactly six traced thread entries. Missing tools or failed bpftrace startup skip; fewer active threads fail with trace dump.
