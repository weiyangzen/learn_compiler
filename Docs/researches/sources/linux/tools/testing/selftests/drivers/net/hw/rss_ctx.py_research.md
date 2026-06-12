# Research: sources/linux/tools/testing/selftests/drivers/net/hw/rss_ctx.py

## Purpose
This is the main functional RSS context test suite. It verifies RSS key and indirection programming, queue-count reconfiguration rules, dynamic table resizing, hitless key updates, context dump APIs, ntuple steering into contexts, overlapping contexts, busy deletion rejection, queue offsets, default-context rules, and context persistence across interface down/up cycles.

## Important APIs and Data Structures
The suite combines `ethtool -x/-X/-N`, `EthtoolFamily.rss_get()`, `NetdevFamily.qstats_get()`, `GenerateTraffic`, and many kselftest assertions. RSS contexts are identified by context IDs returned from `ethtool -X context new`; ntuple rules bind flows to those contexts. Queue counters are represented as lists indexed by RX queue ID.

## Control Flow
`main()` prepares `NetDrvEpEnv`, stores `context_cnt` discovery state, and runs a fixed list of RSS tests. Most cases configure known RSS tables, generate traffic, sample queue counters, and verify traffic appears only on expected queues. The context tests allocate pairs of queues per context, add flow rules for random ports, then test creation, deletion, overlap, out-of-order removal, and ifdown persistence.

## Dependencies
The file requires a local/remote endpoint, iperf3 traffic generation, netdev queue stats, ethtool RSS and ntuple support, and sufficient hardware queues for the broader context cases. Some cases are marked disruptive because they cycle link state.

## Integration Points
It exercises the intersection of ethtool RSS configuration, ntuple classifier rules, driver channel reconfiguration, netdev qstats, and live traffic. It is a high-value regression suite for drivers that support additional RSS contexts.

## Risks
Tests are sensitive to background traffic, queue-stat update latency, skewed flow distribution, and limited device queue/context counts. Many operations mutate persistent NIC state, so deferred cleanup is critical. The `context_cnt` heuristic is opportunistic because there is no direct context-count API.

## Test and Build Signals
Passing signals are correct queue distribution, rejected invalid reconfiguration, stable counters during key updates, complete context dumps without duplicates, and preserved contexts/rules across ifdown/up. Skips occur for missing ntuple support, too few queues, unsupported extra contexts, missing queue stats, or unreachable remote after link cycling.
