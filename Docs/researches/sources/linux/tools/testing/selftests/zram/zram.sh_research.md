# Research: sources/linux/tools/testing/selftests/zram/zram.sh

## Purpose
Top-level zram selftest runner that loads shared helpers and runs the individual zram scenarios.

## Important APIs/Data Structures
Defines `run_zram()` and sources `zram_lib.sh`, `zram01.sh`, and `zram02.sh`.

## Control Flow
The script checks prerequisites, prepares zram devices, invokes scenario functions, and performs cleanup through the shared library on exit.

## Dependencies
Depends on shell, root/kernel zram access, sysfs zram controls, and helper scripts in the same directory.

## Integration Points
Acts as the kselftest entry point for zram functionality tests.

## Risks
Requires privileges and mutable block devices; missing modules or busy swap/mount state can cause skips or cleanup failures.

## Test/Build Signals
Pass/fail is reported by the sourced scenario scripts and cleanup status.
