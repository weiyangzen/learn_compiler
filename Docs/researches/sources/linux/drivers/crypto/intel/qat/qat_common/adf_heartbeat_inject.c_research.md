# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_heartbeat_inject.c

## Purpose
Implements synthetic heartbeat failure injection for debug/testing builds by either forcing heartbeat counters to fail or stretching the firmware timer.

## Important APIs/Data Structures
Exports `adf_heartbeat_inject_error` when `CONFIG_CRYPTO_DEV_QAT_ERROR_INJECTION` is enabled.

## Control Flow
The helper chooses an injection strategy based on hardware support. It may disable arbitration threads or directly poison heartbeat counters so normal polling logic in `adf_heartbeat.c` observes a stalled response path.

## Dependencies
Relies on admin heartbeat timer programming, random-number helpers, heartbeat state layout, and hardware hooks such as `adf_disable_arb_thd` and possible counter-fail support.

## Integration Points
Only reachable through the heartbeat debugfs `inject_error` file.

## Risks
By design this can leave the device in a deliberately broken state and should remain tightly feature-gated. Implementation must match platform capabilities to avoid crashing instead of simulating failure.

## Test/Build Signals
Successful debugfs-triggered injection and subsequent heartbeat fault detection are the intended validation signals.
