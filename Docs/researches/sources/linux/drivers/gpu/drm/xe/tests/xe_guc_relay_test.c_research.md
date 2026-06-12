# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_guc_relay_test.c

## Purpose
This KUnit file validates GuC relay message handling for PF, VF, loopback test commands, malformed messages, and not-ready behavior.

## Important APIs/Data Structures
It defines test constants `TEST_RID`, `TEST_VFID`, `TEST_LEN`, `TEST_ACTION`, `TEST_DATA(n)`, payload arrays for GuC-to-PF and GuC-to-VF events, and replacement CT send/receive stubs. Test groups cover PF relay, VF relay, and no-relay behavior.

## Control Flow
Initialization creates a fake relay and stubs total VF count. PF cases reject malformed lengths/payloads, validate bad origin/type handling, simulate CT send failures, and test loopback nop/echo/fail/busy/retry behavior. VF cases reject malformed GuC-to-VF messages. No-relay cases ensure messages or sends are dropped/rejected when relay is not ready.

## Dependencies
It depends on KUnit, static stubbing, GuC CT send/receive APIs, relay message format constants, and SR-IOV relay state.

## Integration Points
The suite protects PF/VF relay code used for SR-IOV communication through GuC CT messages and event delivery.

## Risks
Message length validation is security-sensitive because relay payloads cross PF/VF boundaries. Retry/busy loopback behavior can hide livelocks if not bounded.

## Test/Build Signals
Suites are `pf_relay`, `vf_relay`, and `no_relay`. Passing signals include correct error returns for malformed messages, expected PF2GUC send formatting, loopback responses, and not-ready rejection.
