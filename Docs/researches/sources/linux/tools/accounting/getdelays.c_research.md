# Research: sources/linux/tools/accounting/getdelays.c

## Purpose
`getdelays.c` is a userspace sample utility for querying Linux task delay-accounting, I/O accounting, context-switch, and cgroup stats through the taskstats generic netlink interface.

## Important APIs/Data Structures
`struct msgtemplate` wraps netlink, generic netlink, and attribute headers plus a data buffer. Helpers include `create_nl_socket`, `recv_taskstats_msg`, `get_family_id`, `print_delayacct`, `task_context_switch_counts`, `print_cgroupstats`, and `print_ioacct`. Macros parse generic netlink attributes and format delay values.

## Control Flow
`main` parses options selecting PID/TGID/cgroup queries, verbose output, command execution, or listener mode. It opens a generic netlink socket, resolves the `TASKSTATS_GENL_NAME` family, sends taskstats commands for selected IDs or CPU masks, receives nested attributes, and dispatches taskstats or cgroupstats printers. In command mode it can fork/exec a program and report the child after completion.

## Dependencies
It depends on libc process/socket APIs, generic netlink UAPI, `linux/taskstats.h`, `linux/cgroupstats.h`, and kernel taskstats/delayacct support.

## Integration Points
Built by `tools/accounting/Makefile`. It demonstrates the kernel taskstats ABI and complements `delaytop.c` with one-shot or scripted queries.

## Risks
Generic netlink message parsing must handle nested attributes and kernel version differences. CPU count is capped by `MAX_CPUS`. Delay accounting fields only carry useful data if the kernel has accounting enabled for the target tasks.

## Test/Build Signals
Compile with the accounting Makefile. Runtime signals include family ID lookup, successful PID/TGID query, readable delay/I/O/context-switch output, and useful errors when permissions or kernel support are missing.
