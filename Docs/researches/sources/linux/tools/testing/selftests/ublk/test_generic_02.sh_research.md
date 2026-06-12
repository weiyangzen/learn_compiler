# Research: sources/linux/tools/testing/selftests/ublk/test_generic_02.sh

## Purpose
This shell test checks that ublk dispatch does not reorder sequential write I/O on a multi-queue null target.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires `bpftrace` and `fio`, adds a two-queue null target, starts `trace/seq_io.bt` for the device, waits for the BPFTRACE_READY marker, runs CPU-pinned sequential write fio, then fails if bpftrace reports `out_of_order:`.

## Dependencies
`test_common.sh`, `bpftrace`, `fio`, taskset, trace script `trace/seq_io.bt`, root, and ublk null target support.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Bpftrace attachment and tracing are kernel/config dependent. The test assumes CPU pinning and trace script semantics isolate ordering issues.

## Test/Build Signals
No out-of-order lines and fio exit 0 pass. Missing tools or failed bpftrace startup skip; detected reordering fails with diagnostic output.
