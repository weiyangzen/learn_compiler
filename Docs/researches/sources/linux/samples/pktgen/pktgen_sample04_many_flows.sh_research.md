# Research: sources/linux/samples/pktgen/pktgen_sample04_many_flows.sh

## Purpose
Generate many concurrent pktgen flows by randomizing source IPs and controlling flow table size and per-flow burst length.

## Important APIs/Data Structures
Uses `FLOWS`, `FLOWLEN`, `IPSRC_RND`, `FLOW_SEQ`, and fixed source range `198.18.0.0/15` in addition to the shared pktgen parameters. Per-thread device names follow `DEV@thread`.

## Control Flow
After setup and validation, the script rejects `BURST`, computes source address bounds, resets pktgen unless appending, loops over configured threads, assigns each device, programs destination and source randomization, sets `flows` and `flowlen`, enables sequential flow emission, then starts and reports.

## Dependencies
Requires pktgen procfs, root, helper scripts, and IPv4 source range parsing from `functions.sh`.

## Integration Points
Exercises pktgen flow table behavior and receiver-side flow lookup/cache behavior.

## Risks
The hard-coded IPv4 source range is used even when IPv6 destination mode is selected. High flow counts can stress receivers and pktgen memory.

## Test/Build Signals
No build step. Runtime validation is per-thread `Result:` output and accepted `flows`/`flowlen` settings.
