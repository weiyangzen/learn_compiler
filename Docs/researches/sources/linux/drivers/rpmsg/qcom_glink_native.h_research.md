# Research: sources/linux/drivers/rpmsg/qcom_glink_native.h

## Purpose
Declares the Qualcomm GLINK native transport interface shared between the protocol core and concrete pipe transports.

## Important APIs/Data Structures
Feature bits include `GLINK_FEATURE_INTENT_REUSE`, `GLINK_FEATURE_MIGRATION`, and `GLINK_FEATURE_TRACER_PKT`. `struct qcom_glink_pipe` defines pipe length and callbacks for availability, peek, advance, write, and kick. Public functions are `qcom_glink_native_probe()`, `qcom_glink_native_remove()`, and `qcom_glink_native_rx()`.

## Control Flow
The header defines no runtime logic. Pipe providers call probe with RX/TX pipe callbacks and then call `qcom_glink_native_rx()` when data arrives.

## Dependencies
Uses Linux types and forward declarations for `struct device` and `struct qcom_glink`.

## Integration Points
Included by GLINK native implementation and GLINK transports such as RPM/SMEM providers that supply pipe operations.

## Risks
Pipe callbacks form the transport contract; incorrect `avail`, `peek`, `advance`, `write`, or `kick` behavior can corrupt protocol framing. The `intentless` probe argument changes core send/receive semantics.

## Test/Build Signals
Build validation is successful compilation of GLINK native and transport providers against this interface. Runtime validation should exercise RX notification, TX writes, and removal through the declared API.
