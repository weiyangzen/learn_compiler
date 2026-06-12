# Research: sources/linux/samples/pktgen/functions.sh

## Purpose

Common bash utility library for pktgen sample scripts, covering logging, procfs command writes, root escalation, interface/CPU discovery, and address/port parsing helpers.

## Important APIs and Data Structures

Defines `err`, `warn`, `info`, `pg_ctrl`, `pg_thread`, `pg_set`, `proc_cmd`, `pgset`, `trap_exit`, `root_check_run_with_sudo`, `get_iface_node`, `get_iface_irqs`, `get_node_cpus`, `validate_addr`, `validate_addr6`, `parse_addr`, and related helpers.

## Control Flow

Scripts source this file, then use `pg_*` wrappers to write commands under `/proc/net/pktgen`. `proc_cmd` validates proc file existence/writability, writes the command, and checks `Result:` status. Root helper re-execs through sudo when needed; parsing helpers validate and expand IPv4/IPv6/CIDR and port ranges for later pktgen configuration.

## Dependencies

Depends on bash 3+ features, `/proc/net/pktgen`, sysfs network device topology, `/proc/interrupts`, common shell utilities, and optional sudo.

## Integration Points

Used by `pktgen_bench_xmit_mode_netif_receive.sh` and related pktgen scripts as the shared control-plane library.

## Risks

`set -o errexit` affects all sourcing scripts; procfs writes require root and loaded pktgen module; IPv6 parsing uses shell arithmetic and string expansion that can be sensitive to unusual input; `pgset` is retained as obsolete compatibility.

## Test and Build Signals

Runtime signals are successful proc command writes with `Result: OK`, valid address/port expansion, correct cleanup trap setup, and clear error exits for missing proc files or permissions.
