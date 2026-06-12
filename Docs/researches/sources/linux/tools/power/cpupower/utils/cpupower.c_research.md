# Research: sources/linux/tools/power/cpupower/utils/cpupower.c

## Purpose
This is the main executable entry point for cpupower. It parses global options, initializes shared CPU state and x86 capability information, enforces root-only subcommands, and dispatches to built-in command handlers.

## Important APIs/Data Structures
Important globals are `cpupower_cpu_info`, `run_as_root`, `base_cpu`, `cpus_chosen`, `online_cpus`, and `offline_cpus`. `struct cmd_struct` maps command names to handler functions and a `needs_root` flag. The `commands[]` table includes frequency, idle, powercap, generic set/info, monitor, and help commands.

## Control Flow
`main` allocates bitmasks sized by configured processor count, strips the program name, parses global options (`--cpu`, `--version`, help, debug when enabled), sets locale/textdomain, rewrites `<cmd> --help` to `help <cmd>`, picks `base_cpu` from `sched_getcpu`, reads CPU info, optionally tries to load the x86 `msr` module for root, finds the command table entry, checks root requirements, invokes the handler, and frees global masks before returning.

## Dependencies
It depends on libc/POSIX APIs, `sched_getcpu`, `uname`, `stat`, `system`, gettext, `helpers/helpers.h`, `helpers/bitmask.h`, and command prototypes from `builtin.h`.

## Integration Points
Every listed cpupower command is reached through this file. The global CPU mask set by `-c/--cpu` is consumed by command modules, and `cpupower_cpu_info` is consumed by boost, MSR, idle-monitor, and AMD/Intel helper paths.

## Risks
Bitmask allocation failures are not checked. Global option parsing only handles leading options before the command. The `-c` missing-argument check uses `*argc < 2` inside a loop over remaining options, which is adequate for common use but not a full bounds check on `x+1`. Loading `msr` via `system("modprobe msr")` is Linux/x86-specific and only attempted for x86_64 root users.

## Test/Build Signals
Build should link all command handlers. Smoke tests include `cpupower --help`, `--version`, invalid global options, `-c all`, parsed CPU lists/ranges, non-root root-only command rejection, and `<command> --help` man-page redirection.
