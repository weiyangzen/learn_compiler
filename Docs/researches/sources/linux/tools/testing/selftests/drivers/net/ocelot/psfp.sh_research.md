# Research: sources/linux/tools/testing/selftests/drivers/net/ocelot/psfp.sh

## Purpose
This Ocelot selftest validates Per-Stream Filtering and Policing gate behavior. It checks that scheduled isochron packets pass when sent during an open gate interval and are dropped when sent during a closed interval.

## Important APIs/data structures
Constants define stream VLAN/priority, packet count, cycle time, gate duration, fudge factor, and time shift. `PSFP()` returns Ocelot's PSFP chain number `30000`. Helpers create PSFP chains, inspect filter packet/drop stats, configure ETF/mqprio/txtime, run isochron traffic, and debug dropped/received packet timing.

## Control flow
Setup builds a VLAN-filtering bridge, adds a static FDB entry, installs a PSFP gate filter on `swp1`, configures `h1` for SO_TXTIME, starts PHC/PTP synchronization, and confirms no initial matches. `test_gate_in_band` sends in the open slot and expects all packets; `test_gate_out_of_band` shifts base time into the closed slot and expects none.

## Dependencies
It sources `tc_common.sh`, `lib.sh`, and `tsn_lib.sh`. It requires Ocelot hardware, `tc` gate/ETF/mqprio offload, `ptp4l`, `phc2sys`, `isochron`, bridge/VLAN support, and hardware timestamping.

## Integration points
The script integrates TC flower/gate offload, bridge FDB programming, PTP time sync, ETF txtime scheduling, and Ocelot PSFP chain mapping.

## Risks
Timing sensitivity is high; the script uses conservative 10 ms cycles and a fudge factor, but kernel overhead, clock sync quality, or missing hardware timestamps can cause failures. It assumes h1 and h2 share a PHC on the target platform.

## Test/build signals
`log_test` reports `In band` and `Out of band`. On failure it prints detailed isochron timing diagnostics before cleanup.
