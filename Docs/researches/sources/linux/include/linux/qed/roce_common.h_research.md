# Research: sources/linux/include/linux/qed/roce_common.h

## Purpose
This header defines RoCE-specific firmware constants and asynchronous event identifiers for QED RDMA support.

## Important APIs/data structures
The constants describe maximum inline data, maximum single SQ WQE size, RoCE QP limits, DCQCN NP/RP limits, and the DIF enable bit in memory-window/lkey encoding. `enum roce_async_events_type` enumerates firmware-to-driver events such as communication established, SQ drained, SRQ limit, CQ error, local access errors, QP catastrophic errors, destroy-QP completion, and XRC-related failures.

## Control flow
The header has no functions. Control flow is implicit: firmware reports one of the enum values and RDMA driver code maps it to completion, notification, resource cleanup, or error handling.

## Dependencies
It depends only on the surrounding QED firmware type environment. The enum values are part of the shared firmware-driver contract and must remain synchronized with firmware event encodings.

## Integration points
RoCE queue-pair creation and completion/error paths use the constants for sizing and capability checks. Event dispatch in the QEDR driver uses `roce_async_events_type` to translate hardware events into RDMA core events or driver-specific teardown actions.

## Risks
Event-number drift is the main risk: changing the order or values can cause firmware events to be misinterpreted. Resource limit constants also affect allocation sizing and may cause either rejected valid workloads or overcommit against firmware capabilities.

## Test/build signals
Builds should compile RoCE consumers without redefining these constants. Runtime signals include correct RDMA CM connection establishment, CQ/SRQ error propagation, and successful QP-destroy completion handling under RoCE error-injection or stress tests.
