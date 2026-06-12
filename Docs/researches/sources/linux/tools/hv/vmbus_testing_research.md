# Research: sources/linux/tools/hv/vmbus_testing

## Purpose

`vmbus_testing` is a Python command-line tool for controlling Hyper-V driver fuzz/delay test attributes exposed in debugfs.

## Important APIs and Data Structures

- `debugfs_hyperv_path = /sys/kernel/debug/hyperv` is the root scanned for devices and test files.
- `dev_state` models on/off state values.
- `f_names` names debugfs files: `fuzz_test_state`, `fuzz_test_buffer_interrupt_delay`, and `fuzz_test_message_delay`.
- `recursive_file_lookup()` builds a mapping from device debugfs directories to their test files.
- Subcommands cover delay setup, enable/disable all, enable/disable single, and view all/single.

## Control Flow

On import/startup the script checks the debugfs root exists. `main()` builds the file map, parses arguments, validates path/action combinations, optionally enables a single device, then dispatches to delay setup, disable, or view functions. Delay setup validates values and writes microsecond delays to the relevant debugfs files.

## Dependencies

It depends on Python 3, `argparse`, `glob`, write access to Hyper-V debugfs, and kernel debugfs attributes created by the Hyper-V debugfs implementation.

## Integration Points

The script directly manipulates files under `/sys/kernel/debug/hyperv` to enable test behavior in Hyper-V drivers. It complements `lsvmbus`, which helps identify VMBus devices.

## Risks

It exits at import time if debugfs is unavailable, which limits reuse as a module. Recursive scanning assumes the debugfs directory depth used by the kernel implementation. Writing delay or state values affects live Hyper-V device behavior and should be restricted to test environments.

## Test and Build Signals

There is no compile step. Runtime signals include `view_all` showing testing state per device, `delay` writes reflected by subsequent reads, and validation errors for missing paths or out-of-range delay values.
