# Research: sources/linux/tools/testing/selftests/cgroup/with_stress.sh

## Purpose
This generic shell harness runs a command repeatedly while one or more background stress functions operate against the cgroup v2 hierarchy. It is used to make cgroup selftests run under concurrent fork and controller-toggling pressure.

## Important APIs/Data Structures
Functions include `stress_fork()`, `stress_subsys()`, and `init_and_check()`. Arrays `stresses` and `stress_pids` track selected stress functions and their background process ids. Options select controller (`-c`), duration (`-d`), and stressors (`-s`).

## Control Flow
The script parses options, locates cgroup v2, verifies the selected controller can be enabled and disabled, starts each stressor in the background, repeatedly runs the remaining command until duration expires or the command fails, then terminates and waits for stress processes.

## Dependencies
It depends on bash, `mount`, `date`, `/usr/bin/true`, cgroup v2 `cgroup.subtree_control`, and a command to execute under stress. The default controller is `cpuset`.

## Integration Points
`test_stress.sh` invokes this harness with `subsys` and `fork` stressors around `test_core`. Other cgroup tests can reuse it with different command lines or controllers.

## Risks
Background stressors directly mutate root `cgroup.subtree_control` and fork frequently. The command is invoked as `$*`, so arguments with complex quoting may not preserve boundaries. Cleanup sends SIGTERM to stressors after the loop.

## Test/Build Signals
Exit code 4 indicates skip during setup. Otherwise the script exits with the last command result, stopping early if the command returns nonzero.
