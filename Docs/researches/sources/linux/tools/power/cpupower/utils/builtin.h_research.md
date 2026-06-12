# Research: sources/linux/tools/power/cpupower/utils/builtin.h

## Purpose
This header declares the cpupower subcommand entry points consumed by the top-level `cpupower.c` dispatcher. It is the command registry's compile-time interface.

## Important APIs/Data Structures
The exported functions are `cmd_set`, `cmd_info`, `cmd_freq_set`, `cmd_freq_info`, `cmd_idle_set`, `cmd_idle_info`, `cmd_cap_info`, `cmd_cap_set`, and `cmd_monitor`. Each follows the same argc/argv-style signature and returns an integer process status or negative error code.

## Control Flow
The header itself has no runtime control flow. `cpupower.c` includes it, places these function pointers into `commands[]`, and dispatches based on the first non-global command-line argument.

## Dependencies
It has only a header guard and does not include other headers. The prototypes rely on C's ordinary pointer compatibility for the concrete definitions, several of which are implemented with `char **argv` while the declarations use `const char **argv`.

## Integration Points
This is the link between the central command parser and the individual command modules: cpufreq, cpuidle, powercap, generic power settings, generic power info, and monitor.

## Risks
The constness mismatch between declarations and definitions can produce compiler warnings depending on flags. Missing a prototype here prevents a command from being cleanly registered in `cpupower.c`; adding a prototype without adding it to the command table does not expose the command.

## Test/Build Signals
The build should catch missing command symbols at link time. A smoke test is `cpupower help`, which enumerates the commands registered through the functions declared here.
