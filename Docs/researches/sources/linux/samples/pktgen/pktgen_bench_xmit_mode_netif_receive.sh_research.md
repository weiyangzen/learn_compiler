# Research: sources/linux/samples/pktgen/pktgen_bench_xmit_mode_netif_receive.sh

## Purpose

Pktgen benchmark script for injecting generated packets into the software RX path via `xmit_mode netif_receive`, primarily to measure ingress qdisc overhead.

## Important APIs and Data Structures

Sources `functions.sh` and `parameters.sh`, uses `root_check_run_with_sudo`, `trap_exit`, address/port parsers, `pg_ctrl`, `pg_thread`, and `pg_set`, and reads result sections from `/proc/net/pktgen/<dev>`.

## Control Flow

The script elevates to root, parses parameters, supplies defaults for destination IP/MAC, burst, and count, validates address/ports, resets pktgen, assigns one generated device per thread, configures packet size/delay/count/queue flags/destinations/ports, sets `xmit_mode netif_receive` and burst, starts pktgen, then prints per-device results.

## Dependencies

Depends on bash, pktgen procfs interface, root permissions, a named network device, optional IPv6 and UDP destination settings, and helper functions from the sourced files.

## Integration Points

Uses the shared pktgen library and parameter parser; intended for software RX/ingress qdisc benchmarking without requiring a valid hardware destination.

## Risks

`pg_ctrl reset` clears previous pktgen state unless append mode trap behavior is used elsewhere; invalid destination MAC is intentional for drop-path benchmarking; high counts/bursts can consume CPU heavily.

## Test and Build Signals

Runtime signals are successful device/thread setup, `Running...` then `Done`, and `Result:` sections for each configured device showing packet generation statistics.
