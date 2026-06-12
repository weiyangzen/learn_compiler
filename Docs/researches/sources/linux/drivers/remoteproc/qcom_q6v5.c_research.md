# Research: sources/linux/drivers/remoteproc/qcom_q6v5.c

## Purpose
`qcom_q6v5.c` is the shared Qualcomm Q6v5 remoteproc lifecycle helper. It centralizes SMP2P stop signaling, QMP load-state votes, interconnect bandwidth voting, ready/stop completions, handover handling, watchdog/fatal crash reporting, and panic-time stop assertion for multiple Qualcomm remote processor drivers.

## Important APIs/Data Structures
The public API exported from this file is `qcom_q6v5_init()`, `qcom_q6v5_deinit()`, `qcom_q6v5_prepare()`, `qcom_q6v5_unprepare()`, `qcom_q6v5_request_stop()`, `qcom_q6v5_wait_for_start()`, and `qcom_q6v5_panic()`. The file operates on `struct qcom_q6v5` from `qcom_q6v5.h`, including IRQ numbers, stop SMEM state, QMP handle, interconnect path, completions, `running`, `handover_issued`, and an optional `handover` callback. Internal interrupt handlers cover `wdog`, `fatal`, `ready`, `handover`, and `stop-ack`.

## Control Flow
Probe-time users call `qcom_q6v5_init()`, which obtains named IRQs, registers threaded IRQ handlers, disables the handover IRQ until boot, gets the `"stop"` SMEM state, optionally gets a QMP endpoint/load-state string, and gets an interconnect path. Start paths call `qcom_q6v5_prepare()`, which votes maximum interconnect bandwidth, toggles load state on, resets completions, marks the remote running, and enables the handover IRQ. Remote-specific code then boots firmware and calls `qcom_q6v5_wait_for_start()`, which waits for the ready IRQ completion. Stop paths call `qcom_q6v5_request_stop()`, which sets the SMP2P stop bit unless the remote is not running or sysmon already acknowledged shutdown, waits up to five seconds for stop-ack, and clears the bit. `qcom_q6v5_unprepare()` disables handover IRQ, toggles load state off, drops the interconnect vote, and returns whether handover had not happened.

## Dependencies
The file depends on Linux IRQ, completion, remoteproc, interconnect, QMP AOSS, SMEM, and SMEM state APIs. It also depends on `qcom_sysmon_shutdown_acked()` from the Qualcomm common/sysmon integration and on remoteproc crash reporting with `rproc_report_crash()`.

## Integration Points
Downstream drivers embed `struct qcom_q6v5` in their private state and supply `rproc`, crash-reason SMEM IDs, optional load-state names, and optional handover callbacks. Watchdog and fatal IRQs report crashes into remoteproc core. The handover IRQ is the point where proxy resources such as clocks, regulators, or power domains can be dropped after the remote takes over.

## Risks
The stop path relies on correct device-tree IRQ and SMEM state wiring; missing or wrong stop bits can leave shutdown timing out. `qcom_q6v5_unprepare()` ignores failures from load-state and interconnect vote removal, so cleanup failures are only logged indirectly. Handover is intentionally single-shot and logs repeated handover IRQs; drivers that do not handle the no-handover return must avoid leaking proxy resources.

## Test/Build Signals
Build coverage requires the Qualcomm remoteproc drivers that link these exported symbols. Runtime signals include successful acquisition of `wdog`, `fatal`, `ready`, `handover`, and `stop-ack` IRQs, QMP load-state availability when a load-state name is provided, ready IRQ completion during boot, stop-ack completion during shutdown, and remoteproc crash reports on watchdog/fatal interrupts.
