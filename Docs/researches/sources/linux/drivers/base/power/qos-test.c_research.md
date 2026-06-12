# Research: sources/linux/drivers/base/power/qos-test.c

## Purpose
This file contains KUnit tests for the frequency QoS aggregation helpers used by device PM QoS. It verifies min-constraint aggregation, max-default semantics, and request reuse after removal.

## Important APIs/Data Structures
- Test cases:
  `freq_qos_test_min()`, `freq_qos_test_maxdef()`, `freq_qos_test_readd()`.
- Uses `struct freq_constraints` and `struct freq_qos_request`.
- Registers a KUnit suite named `qos-kunit-test`.

## Control Flow
- `freq_qos_test_min()` initializes constraints, adds two minimum-frequency requests, checks max-of-min aggregation, removes them in reverse order, and verifies fallback to the default value.
- `freq_qos_test_maxdef()` confirms that adding requests at `FREQ_QOS_MAX_DEFAULT_VALUE` has no effect until updated, then checks aggregation and removal behavior for maximum-frequency constraints.
- `freq_qos_test_readd()` verifies that a removed `freq_qos_request` can be added again cleanly, guarding against stale internal state after removal.
- The suite registers the three tests through `kunit_test_suites()`.

## Dependencies
- KUnit core.
- Public frequency QoS APIs from `<linux/pm_qos.h>`.
- Standard request and constraint structures used by the PM QoS subsystem.

## Integration Points
- Built only when `CONFIG_PM_QOS_KUNIT_TEST` is enabled by the local makefile.
- Exercises behavior that `drivers/base/power/qos.c` depends on when it routes min/max frequency requests through `freq_qos_*()` helpers.

## Risks
- The tests cover only frequency QoS behavior, not resume-latency, latency-tolerance, or flag request handling.
- They validate aggregation semantics in memory only, so sysfs exposure and device-lifetime interactions are outside their scope.

## Test/Build Signals
- The file itself is a build/test signal: if `CONFIG_PM_QOS_KUNIT_TEST=y`, the suite should appear and all three cases should pass.
- Particularly valuable assertions are:
  default-value no-op handling for max constraints and reuse of a request object after removal.
