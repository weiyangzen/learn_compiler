# Research: sources/linux/tools/cgroup/iocost_coef_gen.py

## Purpose
`iocost_coef_gen.py` generates linear I/O cost model coefficients for the cgroup v2 blk-iocost controller by running fio workloads against a block device or test file.

## Important APIs/Data Structures
The script's main helpers are `dir_to_dev()`, `create_testfile()`, `run_fio()`, and `restore_elevator_nomerges()`. It reports `rbps`, `rseqiops`, `rrandiops`, `wbps`, `wseqiops`, and `wrandiops` in the format expected by `io.cost.model`.

## Control Flow
Argument parsing selects a raw `--testdev` or creates `iocost-coef-fio.testfile`. The script checks required commands, identifies the target device and major:minor, saves scheduler and `nomerges`, sets scheduler to `none` and disables merges, runs six fio jobs for sequential/random read/write metrics, restores device settings, and prints the model line.

## Dependencies
It depends on Python 3, `findmnt`, `pv`, `dd`, `fio`, sysfs block queue files, and enough privileges to change scheduler/merge settings and possibly write to raw devices.

## Integration Points
The generated output is intended to be written to `/sys/fs/cgroup/io.cost.model`. It complements the monitor script by calibrating the controller before observation.

## Risks
Using `--testdev` is destructive. Temporary scheduler changes can affect production workloads if restoration fails, though `atexit` is used. Shell command construction assumes trusted paths/options. Long fio runs are hardware-dependent and noisy.

## Test/Build Signals
There is no build step. Runtime validation requires fio completion and final output like `<maj:min> rbps=... rseqiops=...`. Dry checks can verify missing command detection without running destructive workloads.
