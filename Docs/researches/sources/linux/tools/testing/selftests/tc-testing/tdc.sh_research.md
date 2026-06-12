# Research: sources/linux/tools/testing/selftests/tc-testing/tdc.sh

## Purpose
Shell wrapper that preloads many traffic-control classifier, action, emulator, and qdisc kernel modules before launching the Python TDC suite in parallel.

## Important APIs/Data Structures
`try_modprobe` wraps `modprobe -q -R` discovery and `modprobe` load. The final entry point is `./tdc.py -J$(nproc)`.

## Control Flow
For each named module, it checks whether a module exists, logs a skip when it does not, and otherwise loads it. After the module list, it runs the driver with a requested worker count equal to the host CPU count.

## Dependencies
Requires `/bin/sh`, `modprobe`, kernel modules such as `act_*`, `cls_*`, `em_*`, and `sch_*`, plus executable `tdc.py` in the current directory.

## Integration Points
Used as a high-level selftest launcher for tc-testing. It improves coverage for JSON cases that expect qdisc/action/classifier modules to be available but leaves missing modules to surface as skipped or failed tests inside TDC.

## Risks
The wrapper does not stop on individual module-load failures and does not load every qdisc covered by the JSON tree. It assumes current working directory is tc-testing and that the caller has module-loading privileges.

## Test/Build Signals
There is no compile phase. Runtime signal is the propagated exit status from `tdc.py`; module availability messages are diagnostic only.
