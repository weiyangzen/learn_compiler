# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_red.sh

## Purpose
This selftest validates RED and ECN qdisc behavior under backlog pressure. It checks ECN marking below and above thresholds, nodrop behavior, RED early drops, and qevent mirroring for dropped or marked packets.

## Important APIs/Data Structures
`ALL_TESTS` covers pings, `ecn_test`, `ecn_nodrop_test`, `red_test`, `red_qevent_test`, and `ecn_qevent_test`. Constants include `BACKLOG` and `PKTSZ`. Important helpers gather qdisc backlog, marked counters, packet counters, and mirrored counters, then generate traffic with mausezahn.

## Control Flow
Setup builds a three-host/switch topology with TBF bottlenecks on traffic sources or egress. Each test installs a RED qdisc with specific ECN/nodrop/qevent options, builds a target backlog, sends traffic, and checks marking, dropping, or mirroring expectations. Qdiscs are installed and removed around test phases.

## Dependencies
It sources `lib.sh`, sets `CHECK_TC=yes`, and requires `tc` RED/TBF support, mausezahn, qevent block/filter support, mirred action support, and forwarding helpers.

## Integration Points
The file integrates qdisc queue management with packet generators, tc qevent blocks, and ingress mirroring counters. It specifically covers the observable datapath effects of RED queue thresholds and ECN marking.

## Risks
Queue backlog and rate tests are timing-sensitive and can be affected by CPU load, timer granularity, or qdisc implementation differences. Qevent mirroring depends on tc block setup and may not be supported by all drivers/offload paths. Threshold percentages assume deterministic backlog construction.

## Test/Build Signals
Signals include ping success, marking/drop/mirroring percentage checks, and `log_test` entries for each RED/ECN case. The test is shell-only and exits via `EXIT_STATUS`.
