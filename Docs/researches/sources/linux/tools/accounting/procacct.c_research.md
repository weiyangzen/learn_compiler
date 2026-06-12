# Research: sources/linux/tools/accounting/procacct.c

## Purpose
`procacct.c` is a userspace sample for receiving process accounting records through the taskstats generic netlink interface, especially task exit accounting.

## Important APIs/Data Structures
`struct msgtemplate` wraps netlink/generic-netlink headers and payload. Important helpers are `create_nl_socket`, `recv_taskstats_msg`, `get_family_id`, `print_procacct`, and `handle_aggr`. It uses `linux/acct.h`, `linux/taskstats.h`, and device major/minor helpers from `linux/kdev_t.h`.

## Control Flow
`main` parses options, creates a generic netlink socket, resolves the taskstats family ID, registers interest in accounting data, then receives taskstats aggregate messages. `handle_aggr` walks nested attributes and calls `print_procacct` for taskstats payloads. The printer displays process accounting fields such as command, exit code, CPU time, elapsed time, UID/GID, and I/O/accounting metadata.

## Dependencies
It depends on generic netlink, kernel taskstats/acct UAPI headers, libc sockets/polling, and kernel process accounting/taskstats support.

## Integration Points
Built by `tools/accounting/Makefile`. It is a focused companion to `getdelays.c`, using the same netlink family but emphasizing process accounting records.

## Risks
The tool depends on correct nested netlink attribute parsing and may require privileges or kernel configuration support. Kernel taskstats versions can add fields; the printer must tolerate structure version differences.

## Test/Build Signals
Build with `make -C sources/linux/tools/accounting procacct`. Runtime signals include successful taskstats family lookup and printed accounting records when monitored tasks exit.
