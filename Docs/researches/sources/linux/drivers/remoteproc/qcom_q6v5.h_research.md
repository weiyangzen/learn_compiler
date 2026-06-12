# Research: sources/linux/drivers/remoteproc/qcom_q6v5.h

## Purpose
`qcom_q6v5.h` declares the common Q6v5 helper state and exported helper functions used by Qualcomm remoteproc drivers. It is the local contract between shared Q6v5 lifecycle code and subsystem-specific ADSP, PAS, MSS, and WCSS loaders.

## Important APIs/Data Structures
The central structure is `struct qcom_q6v5`. It stores the parent `device`, associated `rproc`, stop `qcom_smem_state`, optional `qmp`, interconnect path, five IRQ numbers, start/stop completions, crash-reason SMEM ID, running and handover state, optional load-state name, and optional handover callback. The declared APIs are initialization/deinitialization, prepare/unprepare, stop request, start wait, and panic stop.

## Control Flow
Drivers allocate `struct qcom_q6v5` inside their private object, initialize it once from probe through `qcom_q6v5_init()`, then call prepare/wait during start and request-stop/unprepare during stop. Panic handlers delegate to `qcom_q6v5_panic()` to assert the stop bit long enough for remote cache flushing.

## Dependencies
The header includes completion and QMP AOSS types and forward-declares `struct icc_path`, `struct rproc`, `struct qcom_smem_state`, and `struct qcom_sysmon`. It assumes users include the platform-device declarations needed for `qcom_q6v5_init()`.

## Integration Points
Every user must provide the platform device so the implementation can resolve named IRQs and SMEM states. The `handover` callback is the hook for releasing proxy resources once firmware signals handover. `qcom_q6v5_request_stop()` optionally integrates with `qcom_sysmon` to avoid duplicate SMP2P stop signaling after a graceful sysmon shutdown was acknowledged.

## Risks
The structure exposes many fields to driver code, so misuse can create lifecycle bugs if users mutate completions, `running`, `handover_issued`, or IRQ numbers outside the helper flow. Missing forward declaration of `struct platform_device` in the header can rely on include ordering from callers or implementation files.

## Test/Build Signals
Compile users should include this header without type conflicts and link against the GPL-exported helper symbols. Runtime validation is indirect through subsystem driver boot/stop tests, especially Q6v5 start-ready, stop-ack, handover, and panic paths.
