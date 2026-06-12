# Research: sources/linux/drivers/scsi/arcmsr/arcmsr_attr.c

## Purpose
This file exposes Areca `arcmsr` host information and firmware message-unit access through sysfs. It provides binary attributes for management-message read/write/clear operations and read-only host attributes for driver counters and firmware metadata.

## Important APIs/Data Structures
- `arcmsr_sysfs_iop_message_read()` reads pending firmware-to-driver message data from `acb->rqbuffer` into the sysfs binary buffer, enforcing `CAP_SYS_ADMIN`.
- `arcmsr_sysfs_iop_message_write()` copies sysfs input into `acb->wqbuffer` and triggers `arcmsr_write_ioctldata2iop()` when the firmware write queue is clear.
- `arcmsr_sysfs_iop_message_clear()` clears both driver-side message rings and asks the IOP side to clear its read queue via `arcmsr_clear_iop2drv_rqueue_buffer()`.
- Binary attributes `mu_read`, `mu_write`, and `mu_clear` are represented as `struct bin_attribute` objects with size limits from `ARCMSR_API_DATA_BUFLEN` or one byte.
- `arcmsr_alloc_sysfs_attr()` and `arcmsr_free_sysfs_attr()` create/remove the binary files on `host->shost_dev.kobj`.
- `DEVICE_ATTR()` instances expose `host_driver_version`, `host_driver_posted_cmd`, `host_driver_reset`, `host_driver_abort`, `host_fw_model`, `host_fw_version`, `host_fw_request_len`, `host_fw_numbers_queue`, `host_fw_sdram_size`, and `host_fw_hd_channels`.
- `arcmsr_host_groups` exports the normal attribute group for the SCSI host template.

## Control Flow
Binary sysfs operations convert the kobject back to `struct Scsi_Host`, then to `struct AdapterControlBlock`. Reads lock `rqbuffer_lock`, copy a circular-buffer span with `CIRC_CNT`/`CIRC_CNT_TO_END`, advance `rqbuf_getIndex`, and, if overflow was recorded, pull more data from the IOP read queue. Writes lock `wqbuffer_lock`; if outstanding write data remains, they prod the IOP and return zero for retry, otherwise they append data to the circular write buffer and may immediately flush it to firmware. Clear resets both rings and buffer-state flags.

## Dependencies
The file depends on Linux sysfs, capabilities, PCI/SCSI host conversion helpers, circular-buffer macros, spinlocks, and the Areca definitions in `arcmsr.h`. Its message operations call helper functions implemented in the HBA source: `arcmsr_get_iop_rqbuffer()`, `arcmsr_Read_iop_rqbuffer_data()`, `arcmsr_write_ioctldata2iop()`, and `arcmsr_clear_iop2drv_rqueue_buffer()`.

## Integration Points
- `arcmsr_hba.c` calls `arcmsr_alloc_sysfs_attr()` during probe after SCSI host registration and calls `arcmsr_free_sysfs_attr()` during removal/free paths.
- The SCSI host template uses `arcmsr_host_groups` so standard host attributes appear with the host device.
- The binary attributes share the same `AdapterControlBlock` ring buffers and flags used by the READ/WRITE BUFFER management-command path in the HBA source.
- Firmware metadata attributes depend on `arcmsr_get_firmware_spec()` having populated model, version, request length, queue count, SDRAM size, and channel count before sysfs reads.

## Risks
- The binary sysfs path is privileged, but it still moves raw firmware management bytes; incorrect buffer length handling could affect firmware control state. The write path rejects counts larger than `ARCMSR_API_DATA_BUFLEN`.
- Ring-buffer correctness depends on matching `rqbuffer_lock` and `wqbuffer_lock` use in interrupt and command paths.
- `arcmsr_sysfs_iop_message_clear()` zeros only `sizeof(struct QBUFFER)` bytes of each local 4096-byte ring after resetting indices; the index reset is what makes old data unreachable.
- Attribute creation is staged; failure unwinds earlier files, but callers must still run the matching cleanup on later probe/remove paths.
- Host attributes read fields without taking a firmware/config lock, so they assume those metadata fields are stable after initialization.

## Test/Build Signals
- Build should verify `arcmsr_host_groups` links against the HBA source and that sysfs binary attribute callbacks match current kernel prototypes.
- Runtime checks should cover root-only access to `mu_read`, `mu_write`, and `mu_clear`; non-admin access should return `-EACCES`.
- Exercise wraparound reads/writes at `ARCMSR_MAX_QBUFFER`, oversize writes returning `-EINVAL`, creation/unwind failures, and remove-time cleanup.
