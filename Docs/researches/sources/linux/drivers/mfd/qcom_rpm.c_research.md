# Research: sources/linux/drivers/mfd/qcom_rpm.c

## Purpose

This file implements the legacy Qualcomm Resource Power Manager MFD core. It maps RPM message RAM, validates firmware version, exposes a synchronized `qcom_rpm_write()` request API for child drivers, handles RPM ACK/error/wakeup interrupts, and populates RPM child devices from device tree.

## Important APIs/Data Structures

- `struct qcom_rpm_resource` maps a logical resource to target, status, select bit, and word count identifiers.
- `struct qcom_rpm_data` holds per-SoC firmware version, resource table, and offsets/sizes for request and acknowledge context/select registers.
- `struct qcom_rpm` stores IPC regmap details, message RAM bases, completion, mutex, ACK status, and selected SoC data.
- Resource tables for APQ8064, MSM8660, MSM8960, IPQ806x, and MDM9615 define supported RPM resource IDs.
- `qcom_rpm_write()` is exported for children to write resource payloads and wait for RPM acknowledgement.

## Control Flow

- `qcom_rpm_probe()` allocates state, enables optional RAM clock, gets named `ack`, `err`, and `wakeup` IRQs, selects match data, maps status/control/request message RAM, and parses the `qcom,ipc` syscon phandle, offset, and bit.
- Probe reads firmware version words from status RAM, verifies the major version against match data, mirrors them into control RAM, and requests the three IRQs.
- It marks ACK and wakeup interrupts as wake sources when possible, then populates child devices.
- `qcom_rpm_write()` validates resource index and payload size, serializes with `rpm->lock`, writes request words, writes select masks, writes the request context state bit, rings the IPC syscon bit, and waits up to five seconds for completion.
- `qcom_rpm_ack_interrupt()` clears ACK select/context registers, ignores notifications, records ACK status, and completes the waiter; `qcom_rpm_err_interrupt()` rings IPC and logs fatal errors.

## Dependencies

- Depends on platform devices, OF properties, OF platform population, MMIO, interrupts, completions, mutexes, syscon regmaps, clocks, and `<linux/mfd/qcom_rpm.h>`.
- Resource IDs come from `<dt-bindings/mfd/qcom-rpm.h>`.
- The `qcom,ipc` property must reference a syscon plus offset and bit used to signal RPM.

## Integration Points

- RPM regulator, clock, and other child drivers call `qcom_rpm_write()` with resource IDs from the SoC table.
- Device-tree compatible selects both protocol version and resource table.
- Message RAM offsets are shared by all child requests, making the `rpm->lock` the serialization point for hardware transactions.
- The parent IRQ handlers provide completion and error status for all child-initiated writes.

## Risks

- `qcom_rpm_write()` casts a `u32[]` select mask to `unsigned long *` for `bitmap_set()`, so assumptions about word size and `RPM_MAX_SEL_SIZE` matter.
- Payload count must exactly match the selected resource size; child driver table mismatches fail with `-EINVAL`.
- ACK timeout is five seconds, so hardware or IPC misconfiguration can stall callers noticeably.
- Firmware major-version mismatch rejects probe; stale compatible strings or wrong SoC data prevent all RPM children from binding.
- Notifications are ignored by the ACK handler, so any future feature relying on RPM notifications needs additional handling.

## Test/Build Signals

- Build signal: exported `qcom_rpm_write()` must be visible to RPM child drivers.
- Probe signal: logs should report RPM firmware version and reject incompatible major versions.
- Transaction signal: successful child requests complete through the ACK interrupt; rejected requests return `-EIO`, missing ACK returns `-ETIMEDOUT`.
- DT signal: missing `qcom,ipc` phandle, offset, bit, or named IRQs should fail probe with clear errors.
