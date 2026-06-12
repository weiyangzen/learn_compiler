# Research: sources/linux/tools/testing/fault-injection/failcmd.sh

## Purpose

`failcmd.sh` runs a command while enabling Linux fault injection for slab or page allocation failures. It configures debugfs fault attributes, marks the child shell with `/proc/self/make-it-fail`, executes the command, and restores settings afterward.

## Important APIs/Data Structures

`FAILCMD_TYPE` selects `failslab` by default or `fail_page_alloc`. `FAULTATTR` points at the selected debugfs fault-injection directory. CLI options configure probability, interval, times, space, verbose, task filtering, stacktrace depth, require/reject address ranges, OOM behavior, and allocator-specific flags. `fault_attr_default()` and `restore_values()` reset fault injection and OOM settings. `exit_if_not_hex()` validates address-range options.

## Control Flow

The script checks root, finds debugfs, validates the selected fault injector, parses options with `getopt`, resets defaults, saves `oom_kill_allocating_task`, applies requested attributes, installs traps for restoration, then runs `bash -c "echo 1 > /proc/self/make-it-fail && exec ..."`.

## Dependencies

It depends on bash, root privileges, mounted debugfs, kernel fault-injection support, `/proc/sys/vm/oom_kill_allocating_task`, GNU `getopt`, and `/proc/self/make-it-fail`.

## Integration Points

It is a generic tool for kernel/userspace tests that need allocation-failure coverage. It integrates with kernel debugfs fault injection documented under `Documentation/fault-injection/`.

## Risks

It mutates global fault-injection and OOM sysctls, so trap-based restoration is critical but cannot protect against all hard kills. The command is composed into a shell string, so unusual arguments can be sensitive to shell quoting. Running with task filtering disabled or high probabilities can destabilize the system.

## Test/Build Signals

There is no build step. Successful setup is indicated by the target command running under fault injection. Early failures report missing root, debugfs, or injector directories. Restoration can be checked by reading fault attributes after exit.
