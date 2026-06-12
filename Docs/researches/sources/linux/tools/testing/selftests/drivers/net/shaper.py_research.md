# Research: sources/linux/tools/testing/selftests/drivers/net/shaper.py

## Purpose
This Python kselftest validates the net shaper generic netlink API for queue, netdev, and node scopes. It checks capability reporting, setting/deleting shapers, grouping queues under nodes, nested delegation, duplicate leaf rejection, and queue-count updates.

## Important APIs/data structures
It uses `NetshaperFamily`, `EthtoolFamily`, `NetDrvEnv`, `NlError`, and helpers such as `get_shapers`, `get_caps`, `set_qshapers`, `set_nshapers`, `basic_groups`, `qgroups`, `delegation`, `queue_update`, and `dup_leaves`. State flags on `cfg` track `queues`, `netdev`, `groups`, `rx_type`, and `nr_queues`.

## Control flow
`main` creates a four-queue-capable `NetDrvEnv`, initializes feature flags, and runs shaper cases. Each case first checks capability support and skips if unsupported. Queue shaper tests set per-queue bandwidth maxima; netdev shaper tests set netdev bandwidth; group tests create queue leaves and node handles, verify exact netlink dumps, delete leaves/nodes, and validate cleanup.

## Dependencies
It depends on the net shaper generic netlink family, ethtool channels for queue counts, `ethtool -L` command execution, and the selftest Python harness.

## Integration points
The script integrates shaper netlink hierarchy semantics with ethtool queue reconfiguration, ensuring shaper objects are cleaned when queues disappear.

## Risks
Many tests are capability-dependent and exact dictionary comparisons assume stable netlink dump ordering and fields. `queue_update` mutates channel counts and must restore them to avoid impacting later tests.

## Test/build signals
Unsupported shaper scopes raise `KsftSkipEx`; invalid duplicate leaves must raise `EINVAL`. Successful cases are reported by `ksft_run`.
