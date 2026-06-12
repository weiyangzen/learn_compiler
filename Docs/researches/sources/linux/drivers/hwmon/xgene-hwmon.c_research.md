# Research: sources/linux/drivers/hwmon/xgene-hwmon.c

## Purpose

This platform hwmon driver exposes APM X-Gene SoC telemetry. It reports SoC temperature, CPU power, IO power, and a critical temperature alarm. It communicates with platform firmware through either the SLIMpro mailbox path for non-ACPI systems or ACPI PCC mailbox/shared-memory channels for ACPI systems.

## Important APIs/data structures

`struct xgene_hwmon_dev` stores device context, mailbox/PCC handles, mailbox client callbacks, read mutex/completion state, synchronous response storage, async event work, async FIFO, hwmon device pointer, critical alarm state, and PCC latency. `struct slimpro_resp_msg` is the packed three-word message format used for both responses and async events.

Important functions include `xgene_hwmon_probe()`, `xgene_hwmon_remove()`, `xgene_hwmon_rd()`, `xgene_hwmon_pcc_rd()`, `xgene_hwmon_reg_map_rd()`, `xgene_hwmon_get_cpu_pwr()`, `xgene_hwmon_get_io_pwr()`, `xgene_hwmon_get_temp()`, `xgene_hwmon_rx_cb()`, `xgene_hwmon_pcc_rx_cb()`, and `xgene_hwmon_evt_work()`.

## Control flow

Probe allocates context, initializes FIFO, workqueue, mutexes, and mailbox client callbacks. In non-ACPI mode it requests mailbox channel 0 with `xgene_hwmon_rx_cb()`. In ACPI mode it matches the ACPI ID, reads the `pcc-channel` property, requests the PCC channel, verifies interrupt-driven TX completion, and computes an extended completion timeout from PCC latency. It then registers the hwmon device and schedules the event worker to process any early queued notifications.

Synchronous sensor reads build firmware messages and call either `xgene_hwmon_rd()` or `xgene_hwmon_pcc_rd()`. Both serialize through `rd_mutex`, mark `resp_pending`, send the message, wait for completion, reject firmware error messages, and copy response words back to the caller. Register-map reads reject invalid sensor data. Temperature conversion sign-extends the raw value and converts Celsius to millidegrees; power combines watt and milliwatt registers, then reports microwatts.

Async callbacks distinguish synchronous replies from notifications. Non-reply messages are queued into a kfifo and processed by `xgene_hwmon_evt_work()`. PCC notification handling may issue a consumer command to fetch the actual alarm payload, then updates `temp_critical_alarm` and calls `sysfs_notify()`.

## Dependencies

The driver depends on hwmon, platform devices, mailbox client APIs, ACPI PCC support, OF matching, kfifo, workqueues, completions, spinlocks, mutexes, and memory-mapped ACPI PCCT shared-memory structures. It uses both OF compatible `apm,xgene-slimpro-hwmon` and ACPI IDs `APMC0D29`/`APMC0D8A`.

## Integration points

It integrates with firmware through SLIMpro or PCC, with hwmon through `hwmon_device_register_with_groups()`, and with userspace through `temp1_input`, `temp1_critical_alarm`, `power1_input`, and `power2_input`. ACPI mode depends on the PCC mailbox controller and the `pcc-channel` device property.

## Risks

The most important risks are concurrency and message classification. `resp_pending` gates synchronous completion, while early callbacks can queue messages before hwmon registration completes. Incorrect classification can either consume an async alarm as a sync reply or leave a sync read to time out. PCC shared-memory status bits must be manipulated in the right order, and the code uses little-endian access helpers plus `READ_ONCE`/`WRITE_ONCE`. FIFO overflow is not explicitly surfaced to userspace. Remove order matters: work is cancelled before unregistering and freeing mailbox resources.

## Test/build signals

Build needs mailbox, hwmon, and ACPI PCC support where ACPI is enabled. Runtime signals include successful mailbox/PCC channel request, hwmon registration as `apm_xgene`, valid temperature and power readings, timeout handling when firmware does not respond, `-ENODATA` for invalid sensor data, and `sysfs_notify()` behavior when critical alarms arrive. Tests should exercise both ACPI and non-ACPI paths.
