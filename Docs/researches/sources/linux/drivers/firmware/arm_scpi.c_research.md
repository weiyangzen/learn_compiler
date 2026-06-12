# Research: sources/linux/drivers/firmware/arm_scpi.c

## Purpose
This file implements the ARM System Control and Power Interface message protocol driver. It exposes SCP firmware services to other kernel code through `struct scpi_ops *get_scpi_ops(void)`, using mailbox channels and shared memory to request clocks, DVFS operating points, sensors, and device power states. It supports both standard SCPI (`arm,scpi`) and legacy pre-1.0 SCPI (`arm,scpi-pre-1.0`) command layouts.

## Important APIs/Data Structures
- `get_scpi_ops()` exports the driver operations after successful probe.
- `struct scpi_ops scpi_ops` provides version, clock, DVFS, OPP, sensor, and device power-state callbacks.
- `struct scpi_drvinfo` is the global driver state: protocol/firmware version, legacy flag, command table, priority bitmap, channel array, exported ops, and per-domain cached DVFS data.
- `struct scpi_chan` wraps one mailbox channel, its TX/RX shared-memory windows, pending RX list, reusable transfer pool, locks, and token counter.
- `struct scpi_xfer` tracks a single command transaction, including command word, status, TX/RX buffers, completion, and list node.
- `struct scpi_shared_mem` and `struct legacy_scpi_shared_mem` describe the firmware-visible memory layout.
- Protocol payload structures include `scp_capabilities`, `clk_get_info`, `clk_set_value`, `legacy_clk_set_value`, `dvfs_info`, `dvfs_set`, `_scpi_sensor_info`, and `dev_pstate_set`.

## Control Flow
Probe allocates `scpi_drvinfo`, counts `mboxes`, maps the paired shared-memory phandles, initializes each `scpi_chan`, allocates a fixed pool of ten `scpi_xfer` objects per channel, and requests the mailbox channels. It chooses the standard or legacy command table, fills the legacy high-priority bitmap, installs the global `scpi_info`, reads firmware capabilities through `scpi_init_versions()`, publishes `scpi_ops`, and populates child platform devices.

All exported operations funnel through `scpi_send_message()`. That function selects a command ID, chooses a channel by round-robin for standard SCPI or by priority bitmap for legacy SCPI, obtains a transfer object from the channel pool, packs the command word, sends it through `mbox_send_message()`, waits up to `MAX_RX_TIMEOUT`, translates SCPI positive status codes to Linux errno values, and returns the transfer to the pool. `scpi_tx_prepare()` writes the payload to shared memory, adds RX-capable commands to `rx_pending`, assigns a token for standard SCPI, and writes the command header. `scpi_handle_remote_msg()` reads the reply command for standard SCPI and calls `scpi_process_cmd()`, which finds the matching pending transfer, copies status/payload from shared memory, zero-fills short replies, and completes the wait.

Clock helpers get ranges and rates or set rates. DVFS helpers fetch and cache domain OPP tables, sort by frequency, translate device clock phandles into DVFS domains, and add OPPs with `dev_pm_opp_add()`. Sensor helpers query capability, metadata, and values, with legacy mode truncating values to 32 bits. Device power helpers are unavailable in the legacy command table.

## Dependencies
The driver depends on the mailbox framework, OF platform/address parsing, device properties, memory-mapped I/O helpers, completions, spinlocks, mutexes, `dev_pm_opp`, sorting, bitfield helpers, and `linux/scpi_protocol.h`. It expects device tree nodes with `mboxes`, `shmem`, compatible shared-memory child nodes, and optional legacy match data.

## Integration Points
The primary integration point is the exported `get_scpi_ops()` symbol, used by child devices and other SCPI clients. Device tree integration is through `scpi_of_match` and `shmem_of_match`. Sysfs exposes `protocol_version` and `firmware_version` through the platform driver's attribute groups. `devm_of_platform_populate()` creates child devices after the protocol is ready.

## Risks
The singleton `scpi_info` means the file assumes one active SCPI provider; multiple instances would conflict. Timeout cleanup calls `scpi_process_cmd()` with the timed-out command, so late firmware replies must not corrupt a reused transfer. Legacy mode lacks command IDs and lengths in replies, so it trusts FIFO ordering and requested RX lengths. DVFS caching is not invalidated during runtime and trusts firmware OPP counts. `scpi_remove()` frees cached DVFS domains only while contiguous entries are non-null, so sparse cached domains would leak later entries. Shared memory layout and endian conversion must remain aligned with firmware expectations.

## Test/Build Signals
The file builds as the `scpi_protocol` platform driver module with `MODULE_DEVICE_TABLE(of, scpi_of_match)`. Useful validation signals are successful probe logs reporting SCP protocol/firmware versions, visible sysfs version attributes, working child device population, mailbox RX completion without `-ETIMEDOUT`, and OPP/sensor clients receiving sane data. Legacy paths need separate testing because command packing, channel priority, clock set payload order, and sensor width differ from standard SCPI.
