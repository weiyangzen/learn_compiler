# Research: sources/linux/samples/pktgen/pktgen_bench_xmit_mode_queue_xmit.sh

## Purpose
Benchmark pktgen injection through the normal egress qdisc path by setting `xmit_mode queue_xmit` on per-thread pktgen devices.

## Important APIs/Data Structures
The script uses the pktgen helper API from `functions.sh`: `pg_ctrl`, `pg_thread`, `pg_set`, `trap_exit`, `err`, and address/port parsing helpers. Runtime state is represented by shell variables from `parameters.sh`, especially `DEV`, `THREADS`, `F_THREAD`, `L_THREAD`, `DEST_IP`, `DST_MAC`, `COUNT`, `PKT_SIZE`, `DELAY`, and `DST_PORT`.

## Control Flow
It loads helpers, re-execs with sudo if needed, parses parameters, establishes defaults, rejects `BURST`, validates address and port ranges, resets pktgen, configures one `DEV@thread` device per selected thread, starts pktgen, and prints each device's result section.

## Dependencies
Requires root, pktgen procfs entries under `/proc/net/pktgen`, and the adjacent `functions.sh` and `parameters.sh`.

## Integration Points
Integrates with kernel pktgen control files and network qdisc transmit path.

## Risks
It can generate high packet rates, mutates global pktgen state with `reset`, and writes only a default destination MAC unless overridden.

## Test/Build Signals
No build step; success is visible from `pg_ctrl start` completion and per-device `Result:` output.
