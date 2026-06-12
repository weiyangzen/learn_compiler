# Research: sources/linux/tools/testing/selftests/firmware/fw_lib.sh

## Purpose
Shared library for firmware loader shell tests, handling module loading, kernel config probing, temporary firmware files, sysctl/proc state changes, and cleanup.

## Important APIs/Data Structures
Defines global paths such as `DIR=/sys/devices/virtual/misc/test_firmware`, firmware filenames, skip code `4`, and helpers including `check_mods`, `check_setup`, `verify_reqs`, `setup_tmp_file`, `proc_set_force_sysfs_fallback`, and `test_finish`.

## Control Flow
Tests source this file, call setup checks, create temporary firmware payloads, optionally alter firmware class parameters, then rely on traps to restore timeouts, paths, proc defaults, and temporary files.

## Dependencies
Requires root, `modprobe`, `test_firmware` module, optional `configs`, `/proc/config.gz`, firmware class sysfs/procfs entries, and optional `xz`/`zstd`.

## Integration Points
Used by `fw_filesystem.sh`, `fw_fallback.sh`, `fw_upload.sh`, and `fw_run_tests.sh` to normalize environment detection and cleanup.

## Risks
Global shell variables are mutable across sourced scripts. Incorrect cleanup can leave firmware class path or fallback policy altered.

## Test/Build Signals
Skip paths print required kernel config and exit `4`; setup success exposes `$FW`, `$FW_INTO_BUF`, and feature booleans for callers.
