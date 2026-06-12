# Research: sources/linux/tools/testing/selftests/drivers/net/hw/pp_alloc_fail.py

## Purpose
This selftest stresses driver resilience when page-pool buffer allocation fails. It injects failures into `page_pool_alloc_netmems` while high-rate traffic runs and checks that the driver reports RX allocation failures while traffic continues.

## Important APIs and Data Structures
Failure injection is configured through `/sys/kernel/debug/fail_function`. Runtime packet and allocation-failure counters are read via `NetdevFamily.qstats_get()`, especially the `rx-alloc-fail` field. `GenerateTraffic` starts long-running iperf3 traffic through the shared endpoint harness.

## Control Flow
`test_pp_alloc()` first confirms the driver exposes `rx-alloc-fail`. It starts traffic, verifies RX packets increase fast enough, enables fail-function injection with interval 511 and probability 100, samples counters for three seconds, and checks that allocation failures rose by at least a conservative threshold based on packet count. It then optionally changes RX ring size with `ethtool -G` while failures are active and verifies traffic still flows. The `finally` block always disables injection, stops traffic, and restores ring size if changed.

## Dependencies
The test requires debugfs fail-function support, kernel function error injection for `page_pool_alloc_netmems`, netdev qstats support, iperf3 via `GenerateTraffic`, and a real endpoint device (`nsim_test=False`).

## Integration Points
It integrates page-pool allocation paths, driver qstats accounting, ethtool ring reconfiguration, and the generic traffic generator. The results expose whether a driver survives allocation pressure without wedging RX.

## Risks
The test modifies global kernel failure-injection state and must clean it up reliably. Thresholds are heuristic, so very low traffic, unusual page-pool batching, or missing qstats accounting can skip rather than fail. Ring resizing during injection is best-effort because some drivers may reject `ethtool -G`.

## Test and Build Signals
Pass signals are sustained traffic, increasing `rx-alloc-fail`, and no traffic loss after optional ring changes. Skip signals include missing debugfs fail-function, absent `rx-alloc-fail`, or failure counts rising too slowly to confirm injection.
