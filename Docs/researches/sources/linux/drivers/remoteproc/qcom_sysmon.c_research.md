# Research: sources/linux/drivers/remoteproc/qcom_sysmon.c

## Purpose
`qcom_sysmon.c` implements Qualcomm sysmon support for remoteproc subsystem restart coordination and graceful shutdown. It bridges remoteproc subdevice lifecycle events to either legacy RPMSG `sys_mon` messages or SSCTL QMI messages, tracks subsystem state, notifies peers, and exposes whether a graceful shutdown was acknowledged.

## Important APIs/Data Structures
`struct qcom_sysmon` stores the remoteproc subdevice, parent rproc, state and locks, global-list node, subsystem name, optional shutdown IRQ, SSCTL version/instance, notifier block, RPMSG endpoint/completions, QMI handle/address, and ack flags. Public exports are `qcom_add_sysmon_subdev()`, `qcom_remove_sysmon_subdev()`, and `qcom_sysmon_shutdown_acked()`. Internal QMI message structures cover shutdown responses, subsystem event requests/responses, and shutdown-ready indications.

## Control Flow
`qcom_add_sysmon_subdev()` allocates a sysmon object, optionally requests `shutdown-ack`, initializes QMI lookup for SSCTL, installs remoteproc subdev callbacks, registers a blocking notifier, and adds the object to a global list. The subdev `prepare`, `start`, `stop`, and `unprepare` callbacks publish before/after powerup/shutdown events and notify other running sysmons. On stop, if the remote did not crash, sysmon waits briefly for SSCTL when configured, then requests graceful shutdown via SSCTL QMI or RPMSG and records `shutdown_acked`. The RPMSG driver binds `sys_mon` endpoints back to the owning remoteproc sysmon. QMI service callbacks bind the proper SSCTL service instance and receive shutdown-ready indications.

## Dependencies
The file depends on remoteproc subdev APIs, Qualcomm common declarations, RPMSG, QMI/QRTR, notifier chains, IRQ, OF IRQ lookup, completions, and string-based SSR event protocol. It relies on remoteproc child lookup for RPMSG endpoint association.

## Integration Points
Subsystem drivers call `qcom_add_sysmon_subdev()` during probe and pass the returned pointer to their Q6v5 stop path. The Q6v5 helper uses `qcom_sysmon_shutdown_acked()` to skip SMP2P stop signaling when graceful shutdown already completed. Sysmon instances notify each other of SSR state transitions through a process-wide blocking notifier list and send those events to firmware through RPMSG or QMI.

## Risks
The snapshot contains a duplicated `.offset = offsetof(...)` line inside `ssctl_subsys_event_req_ei`, which is a build risk. State and endpoint lifetimes are subtle: sysmon notifiers can fire while endpoints or QMI services are absent, and the implementation falls back based on availability. Shutdown acknowledgment has multiple paths (`shutdown_comp`, `ind_comp`, QMI response, RPMSG ack), so platform IRQ/QMI mismatches can create false timeouts. The global list and notifier chain require correct remove ordering to avoid stale callbacks.

## Test/Build Signals
Build should validate QMI element tables and RPMSG driver registration. Runtime signals include RPMSG `sys_mon` probe associating with the correct rproc, SSCTL service discovery for instance 0 or configured version-2 instance, successful before/after SSR notifications, graceful shutdown acks within timeout, and correct `qcom_sysmon_shutdown_acked()` behavior during remoteproc stop.
