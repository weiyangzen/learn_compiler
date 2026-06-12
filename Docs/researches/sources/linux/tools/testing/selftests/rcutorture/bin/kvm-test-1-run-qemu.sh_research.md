# Research: sources/linux/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-qemu.sh

## Purpose
Launches and supervises a single qemu instance for one KVM torture scenario, including affinity, timeout, console capture, and cleanup.

## Important APIs/Data Structures
Important shell entry points/functions: none visible in this file. External commands observed: `sed`, `grep`, `qemu`, `taskset`, `cat`, `echo`, `sleep`, `wait`, `kill`.

## Control Flow
The script initializes environment and temporary/result paths, validates arguments or prerequisites, then runs shell commands in sequence with traps or helper functions for cleanup and status propagation.

## Dependencies
rcutorture result directory conventions, qemu/KVM, shell tools.

## Integration Points
Integrated into the rcutorture KVM automation scripts; callers exchange scenario fragments, result directories, qemu command files, console logs, and suite-specific recheck outputs.

## Risks
automation assumes stable result-directory layout and external tools such as qemu, make, awk, sed, ssh, or taskset; timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Runtime signal is the script exit code: 0 for success, nonzero for failure, and 4 where the script follows kselftest skip conventions. Shell output/log files provide detailed diagnostics.

## Additional Source Signals
- Result data convention: these scripts commonly read or write scenario files, `qemu-cmd`, `Make.out`, `console.log`, `.diags`, `res/` directories, or temporary `mktemp` workspaces depending on the helper.
