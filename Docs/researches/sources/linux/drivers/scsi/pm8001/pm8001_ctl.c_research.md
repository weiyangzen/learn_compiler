# Research: sources/linux/drivers/scsi/pm8001/pm8001_ctl.c

## Purpose

`pm8001_ctl.c` provides the pm8001 driver's SCSI-host sysfs control and diagnostic surface. It exposes controller identity, firmware versions, SAS capability, runtime logging controls, queue/event-log dumps, fatal/non-fatal dump readers, firmware update entry points, NVMD programming, and low-level MPI health counters. The file is not the normal I/O path; it is the user-visible observability and maintenance layer that bridges sysfs attributes to `struct pm8001_hba_info`, the chip dispatch table, and firmware/NVMD request completions.

## Important APIs and Data Structures

- Sysfs show/store handlers use `class_to_shost()`, `SHOST_TO_SAS_HA()`, and `sha->lldd_ha` to reach `struct pm8001_hba_info`.
- `pm8001_host_groups` exports a single host attribute group containing attributes such as `interface_rev`, `controller_fatal_error`, `fw_version`, `update_fw`, `aap_log`, `iop_log`, `fatal_log`, `non_fatal_log`, `non_fatal_count`, `gsm_log`, queue logs, and MPI state counters.
- `pm8001_sdev_groups` exposes `sas_ata_sdev_attr_group` for SCSI device attributes.
- `struct flash_command` maps sysfs update commands (`set_nvmd`, `update`) to internal command codes.
- `struct error_fw` maps firmware update and local validation errors to text returned by `update_fw`.
- `struct pm8001_ioctl_payload` carries NVMD and firmware-update payloads into chip-specific dispatch methods.
- `DECLARE_COMPLETION_ONSTACK()` and `pm8001_ha->nvmd_completion` synchronize sysfs-triggered firmware/NVMD operations with outbound MPI responses.

## Control Flow

- Read-only identity attributes select either `main_cfg_tbl.pm8001_tbl` or `main_cfg_tbl.pm80xx_tbl` depending on `chip_id`, then format values with `sysfs_emit()`.
- `logging_level` and `non_fatal_count` are simple read/write attributes; writes parse hexadecimal input and update fields in `pm8001_hba_info`.
- Queue and event-log attributes read from DMA-backed regions in `pm8001_ha->memoryMap`, incrementing per-HBA offsets to page through logs over repeated reads.
- `bios_version` builds a get-NVMD request, waits for `nvmd_completion`, and extracts bytes from fixed BIOS offsets in the returned buffer.
- `update_fw` store path requires `CAP_SYS_ADMIN`, blocks concurrent updates with `fw_status == FLASH_IN_PROGRESS`, parses `<command> <firmware-file>`, loads firmware with `request_firmware()`, then dispatches either `pm8001_update_flash()` or `pm8001_set_nvmd()`.
- `pm8001_update_flash()` walks a firmware image by partition headers, sends 4 KiB-ish chunks through `PM8001_CHIP_DISP->fw_flash_update_req()`, waits for completion after each chunk, and fails if firmware returns a terminal error code.
- `pm8001_set_nvmd()` copies a small firmware blob into an ioctl payload and sends it through `PM8001_CHIP_DISP->set_nvmd_req()`.
- MPI health attributes read general status table offsets directly with `pm8001_mr32()` and decode state/error/count fields.

## Dependencies

- Includes `linux/firmware.h` and `linux/slab.h` for firmware loading and allocation.
- Depends on `pm8001_sas.h` for the HBA, SAS host, memory map, ioctl payload, and debug types.
- Depends on `pm8001_ctl.h` for firmware-update constants, BIOS offsets, queue-log sizing, and `pm8001_ctl_aap1_memmap()`.
- Depends on `pm8001_chips.h` for `PM8001_CHIP_DISP` and chip operation callbacks.
- Calls helper functions implemented elsewhere, including `pm80xx_get_fatal_dump()`, `pm80xx_get_non_fatal_dump()`, and `pm8001_get_gsm_dump()`.

## Integration Points

- The host attribute arrays are consumed by the pm8001 SCSI host registration path to attach sysfs files to each HBA.
- Firmware/NVMD requests integrate with `pm8001_hwi.c` or pm80xx chip implementations through dispatch callbacks; completions arrive asynchronously through MPI response handlers that complete `pm8001_ha->nvmd_completion`.
- Log readers expose DMA regions initialized by chip setup and memory allocation code outside this file.
- `update_fw` relies on Linux firmware-class lookup, so the filename supplied through sysfs must resolve under the system firmware search path.
- Fatal and non-fatal dump attributes delegate to pm80xx diagnostic helpers, while `gsm_log` delegates to the pm8001 GSM dump reader.

## Risks

- Several diagnostic readers use `sprintf()` into a sysfs buffer and read raw DMA/MMIO-backed memory; incorrect sizing or uninitialized regions could produce invalid data or overflow risk if constants drift.
- `pm8001_store_update_fw()` uses `sscanf(buf, "%s %s", ...)` into buffers sized from `count`; unusual input still depends on the allocation strategy being large enough for both tokens and terminators.
- Firmware update state is stored in `fw_status` without a dedicated lock in this file; sysfs serialization and simple status checks reduce but do not fully document concurrency guarantees.
- `update_fw` and NVMD paths wait synchronously for firmware completions, so missing outbound responses can stall the sysfs operation.
- Chip-family conditionals must stay aligned with the actual layout of `main_cfg_tbl`; using a pm80xx-only field on `chip_8001` would read the wrong union member.
- The file exposes privileged flash mutation through sysfs; validation is mostly firmware-side plus simple size/parameter checks.

## Test and Build Signals

- Build coverage should compile this file with the pm8001 driver and catch missing dispatch members, attribute declarations, or struct-layout mismatches.
- Runtime smoke signals are the presence and readability of the host sysfs attributes under the pm8001 SCSI host.
- `update_fw` can be tested only with suitable hardware/firmware images; expected user-visible results are `status=0 OK`, a known flash error code, or kernel errors such as `-EACCES`, `-EINVAL`, `-ENOMEM`, or `-EINPROGRESS`.
- Queue/log attributes should be exercised on initialized hardware because they depend on DMA memory map regions and controller configuration table values.
- `bios_version`, `fatal_log`, `non_fatal_log`, and `gsm_log` need hardware response paths; unit-style testing is limited unless HBA structures and dispatch callbacks are faked.
