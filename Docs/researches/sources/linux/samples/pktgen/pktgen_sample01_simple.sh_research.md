# Research: sources/linux/samples/pktgen/pktgen_sample01_simple.sh

## Purpose
Provide the simplest pktgen example: one thread, one interface, and one configured target with flow variation from random UDP source ports.

## Important APIs/Data Structures
The script depends on pktgen helper functions from `functions.sh` and parameter variables from `parameters.sh`. Important pktgen attributes are `count`, `clone_skb`, `pkt_size`, `delay`, `NO_TIMESTAMP`, destination MAC/IP range, optional UDP destination range, `UDPCSUM`, and `UDPSRC_RND`.

## Control Flow
After helper loading and root validation, it sets defaults, requires `DST_MAC`, validates address and optional port ranges, resets pktgen unless in append mode, installs `DEV` on thread 0, configures packet fields, starts pktgen unless appending, and dumps the full device proc entry.

## Dependencies
Requires root access, `/proc/net/pktgen`, the named network interface, and local pktgen shell includes.

## Integration Points
Configures `/proc/net/pktgen/kpktgend_0` and `/proc/net/pktgen/$DEV`.

## Risks
Missing `-m` fails intentionally; `APPEND` mode can compound earlier pktgen configuration; random source ports are incompatible with cloned SKBs if true per-packet randomness is expected.

## Test/Build Signals
No build step. Runtime signal is a populated `/proc/net/pktgen/$DEV` report after `pg_ctrl start`.
