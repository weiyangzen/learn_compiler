# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_lib.sh

## Purpose
Small helper library for QoS throughput tests, measuring ingress and egress rates from ethtool counters.

## Important APIs and Data Structures
Defines `check_rate` and `measure_rate`. `measure_rate` samples a switch ingress counter and host receive counter over ten-second intervals, computes rates with `rate`, and requires at least 2 Gbps ingress before accepting a measurement.

## Control Flow
Callers pass switch ingress device, host receive device, counter name, and label. The helper retries up to six windows, printing measured ingress and egress rates, and returns failure if ingress never reaches the minimum.

## Dependencies
Requires `ethtool_stats_get`, `rate`, and `humanize` from the forwarding library, plus shell arithmetic and sleep.

## Integration Points
Shared by QoS MC-aware and ETS strict tests to provide consistent rate gating and output format.

## Risks
The error message in `check_rate` references `$ir` instead of the local `rate`, so diagnostics can be misleading. Ten-second windows make callers slow. Minimum ingress of 2 Gbps assumes test hardware can generate enough traffic.

## Test/Build Signals
Pass signal is a zero return with two numeric rates on stdout. It is sourced by other tests, not executed directly.
