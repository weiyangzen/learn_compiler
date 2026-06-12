# Research: sources/linux/samples/pktgen/pktgen_sample05_flow_per_thread.sh

## Purpose
Create one deterministic flow per pktgen thread to test receive-side scaling when flows are isolated by source IP.

## Important APIs/Data Structures
Uses shared pktgen helpers and variables plus per-thread source IP assignment `198.18.$((thread+1)).1`. Key pktgen settings are `QUEUE_MAP_CPU`, fixed destination, optional UDP destination randomization, optional checksum, and optional `burst`.

## Control Flow
The script sets defaults (`BURST=32`, `COUNT=0`), validates target data, resets pktgen unless appending, loops over selected threads, creates `DEV@thread`, assigns base transmit settings, pins a unique source IP for each thread, applies burst if nonzero, starts pktgen, and prints summaries.

## Dependencies
Requires root, pktgen procfs, local helper scripts, and enough selected threads for the desired flow count.

## Integration Points
Integrates pktgen thread placement with receive-side flow steering experiments.

## Risks
Source IP construction can exceed valid octets if very high thread numbers are requested. Infinite count can flood until stopped.

## Test/Build Signals
No build step. Success is visible from `Result:` lines for every `DEV@thread`.
