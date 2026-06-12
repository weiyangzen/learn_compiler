# Research: sources/linux/tools/power/cpupower/cpupower-completion.sh

## Purpose

`cpupower-completion.sh` provides bash completion for the `cpupower` command and its major subcommands.

## Important APIs and Data Structures

It defines `_cpupower_commands` and completion functions for frequency info/set, idle info/set, set, monitor, taskset-style CPU selection, and the top-level `_cpupower()` dispatcher. It fills `COMPREPLY` using `compgen`.

## Control Flow

Bash invokes `_cpupower()`, which determines the active subcommand from `COMP_WORDS`. It completes top-level commands/options, then delegates to subcommand-specific functions that either return static flags or dynamic frequencies/governors read from cpufreq sysfs.

## Dependencies

It depends on bash completion internals and optionally `/sys/devices/system/cpu/cpufreq/policy*/scaling_available_*` files for dynamic choices.

## Integration Points

The cpupower Makefile installs this script into the configured bash-completion directory as `cpupower`.

## Risks

The dynamic sysfs command substitutions use `ls | head -1` and assume at least one policy directory. Some flag strings include spacing/comma quirks that can affect completion output.

## Test and Build Signals

Signals include `complete -p cpupower` registering the function and interactive completion for top-level, `frequency-set -g`, and `frequency-set -f` cases.
