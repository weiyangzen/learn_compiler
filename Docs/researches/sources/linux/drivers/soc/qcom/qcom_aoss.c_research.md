# Research: sources/linux/drivers/soc/qcom/qcom_aoss.c

## Purpose
`qcom_aoss.c` implements the Qualcomm Always On Subsystem QMP mailbox driver. It opens a memory-backed QMP channel to AOSS/AOP firmware, sends formatted resource-control messages, and exposes several kernel integration surfaces: the exported `qmp_send()` API, `qmp_get()`/`qmp_put()` phandle lookup helpers, a QDSS clock provider, thermal cooling devices, and debugfs controls for developer-triggered AOSS votes.

## Important APIs/Data Structures
The central state is `struct qmp`, which stores the mapped message RAM, mailbox channel, message offset/size discovered from the descriptor, a wait queue for IRQ-driven acknowledgements, a transmit mutex, clock/cooling/debugfs state, and the owning device. `struct qmp_cooling_device` binds thermal cooling state to a QMP resource name. `struct qmp_debugfs_entry` describes debugfs write-only controls and their AOSS message formats.

The key exported API is `qmp_send(struct qmp *qmp, const char *fmt, ...)`, which formats a message into a fixed 64-byte buffer, writes it with 32-bit MMIO accesses, kicks the mailbox, and waits for firmware to clear the length word. `qmp_get()` resolves a `"qcom,qmp"` phandle and returns the platform driver's `struct qmp`; `qmp_put()` releases the device reference.

## Control Flow
Probe allocates `struct qmp`, maps message RAM, requests mailbox channel 0, installs the IRQ handler, and calls `qmp_open()`. `qmp_open()` validates magic/version, reads local mailbox offset/size, acknowledges remote link state, raises local link/channel state, kicks firmware, and waits on IRQ-woken conditions for each handshake step. After the channel opens, probe registers the QDSS clock, optional thermal cooling devices from child nodes with `#cooling-cells`, stores driver data, and creates debugfs files.

Transmit flow is serialized by `tx_lock`: `qmp_send()` formats the message, writes payload after the length word, writes length, reads back for ordering, kicks the mailbox, and waits up to one second for `qmp_message_empty()`. On timeout it clears the length word and returns `-ETIMEDOUT`.

## Dependencies
The file depends on the mailbox framework, MMIO helpers, platform devices, IRQs, debugfs, common clock provider APIs, thermal cooling APIs, OF platform/phandle helpers, string-choice helpers, and `linux/soc/qcom/qcom_aoss.h`. It also defines tracepoints through `trace-aoss.h`.

## Integration Points
Other drivers can acquire the handle through a device-tree `"qcom,qmp"` phandle and send AOSS messages via `qmp_send()`. The QDSS clock provider lets clock consumers toggle AOSS QDSS resources through clock prepare/unprepare. Thermal zones can bind to child-node cooling devices to send voltage-floor zero-temperature events. Debugfs entries under `qcom_aoss` provide direct message injection for DDR frequency and sleep/collapse prevention.

## Risks
The firmware handshake is sensitive to descriptor layout, magic/version, mailbox offsets, and IRQ delivery; a missing acknowledgement leaves probe failing or sends timing out. `qmp_send()` enforces the 64-byte local buffer but only discovers firmware mailbox size; mismatches could still be a protocol hazard. Cooling registration allocates room for `QMP_NUM_COOLING_RESOURCES` but increments `count` for every child with cooling cells, so device-tree shape must remain within that fixed expectation. `qmp_cooling_devices_remove()` iterates all fixed entries and assumes the array exists when remove runs after probe success. Debugfs writes directly affect low-power votes and should be treated as privileged diagnostics.

## Test/Build Signals
The file is a platform driver with `module_platform_driver(qmp_driver)`, OF matches for multiple AOSS QMP compatibles, exported symbols for client drivers, and runtime debugfs/tracepoint observability. Build coverage must include the clock, mailbox, thermal, debugfs, and QCOM AOSS headers. Runtime signals are successful probe, IRQ-backed QMP open, visible debugfs files, registered `qdss` clock provider, and `qmp_send()` returning zero for clock/debugfs/cooling operations.
