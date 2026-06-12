# Research: sources/linux/tools/testing/selftests/bpf/test_kmod.sh

## Purpose
This shell selftest loads and unloads the kernel module used by BPF kernel-module tests, passing optional module parameters through to the module. It also supports saving and restoring module test output.

## Important APIs/Data Structures
The script uses the kselftest skip code `4`, root checks via `id -u`, module tooling such as `modprobe`, `rmmod`, and `lsmod`, and functions `test_run()`, `test_save()`, and `test_restore()`. Parameters supplied on the command line are forwarded to the module load operation.

## Control Flow
The script exits with skip status if not run as root or if the module object is unavailable. `test_run()` removes any preloaded instance, inserts the module with arguments, and unloads it. Save/restore helpers preserve relevant test state around the module execution.

## Dependencies
It depends on `/bin/sh`, root privileges, kernel module loading support, and a built BPF test module in the expected module path. It assumes the running kernel can load the module built by the selftest tree.

## Integration Points
This script is the user-space driver for BPF module selftests. It connects the kselftest harness to kernel code in `test_kmods/`, especially `bpf_testmod`.

## Risks
Module load/unload modifies kernel state and can fail due to version mismatch, missing privileges, lockdown, module signing policy, or stale loaded instances. Parameters are passed directly, so invalid module options fail at load time.

## Test/Build Signals
Success is a full load/unload cycle with zero exit status. Skip status `4` indicates unsupported environment. Module insertion errors are the key failure signal.
