# Research: sources/linux/tools/testing/selftests/rcutorture/bin/kvm-series.sh

## Purpose
Runs a matrix of torture configs over a commit list, building per config/commit and batching KVM execution.

## Important APIs/Data Structures
Important shell entry points/functions: `do_run_one_qemu`, `cleanup_qemu_batch`, `run_one_qemu`. External commands observed: `awk`, `sed`, `grep`, `qemu`, `make`, `cat`, `echo`, `wait`.

## Control Flow
The script initializes environment and temporary/result paths, validates arguments or prerequisites, then runs shell commands in sequence with traps or helper functions for cleanup and status propagation.

## Dependencies
rcutorture result directory conventions, qemu/KVM, shell tools.

## Integration Points
Integrated into the rcutorture KVM automation scripts; callers exchange scenario fragments, result directories, qemu command files, console logs, and suite-specific recheck outputs.

## Risks
automation assumes stable result-directory layout and external tools such as qemu, make, awk, sed, ssh, or taskset.

## Test/Build Signals
Runtime signal is the script exit code: 0 for success, nonzero for failure, and 4 where the script follows kselftest skip conventions. Shell output/log files provide detailed diagnostics.

## Additional Source Signals
- Result data convention: these scripts commonly read or write scenario files, `qemu-cmd`, `Make.out`, `console.log`, `.diags`, `res/` directories, or temporary `mktemp` workspaces depending on the helper.
