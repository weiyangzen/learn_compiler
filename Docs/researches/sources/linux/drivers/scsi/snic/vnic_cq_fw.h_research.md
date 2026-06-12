# Research: sources/linux/drivers/scsi/snic/vnic_cq_fw.h

## Purpose
This header provides a firmware-specific completion queue service loop for `snic_fw_req` descriptors. It is used for firmware-to-host messages rather than generic CQ descriptors.

## Important APIs/Data Structures
The single inline API is `vnic_cq_fw_service()`, operating on `struct vnic_cq` rings containing `struct snic_fw_req` entries. It decodes descriptor freshness using `snic_color_dec()`.

## Control Flow
The service loop reads the current firmware descriptor, decodes its color, and while new entries are present it invokes the supplied callback with vNIC device, CQ index, and descriptor. It advances `to_clean`, wraps/toggles color at ring end, rereads color, increments work count, and stops at the work budget or callback failure.

## Dependencies
The header depends on `snic_fwint.h` for `struct snic_fw_req` and color decoding, and on `struct vnic_cq` from `vnic_cq.h` being visible to includers.

## Integration Points
`snic_scsi.c` calls this helper from `snic_fwcq_cmpl_handler()` to dispatch firmware version, report-target, SCSI I/O, task-management, reset, ACK, and async-event completions.

## Risks
Like the generic CQ helper, passing `-1` as the work budget means drain all practical entries due to unsigned conversion. Correctness depends on firmware writing the color byte last and on `snic_color_dec()` preserving the read barrier.

## Test/Build Signals
Runtime signals include successful processing of all firmware completion types, no stale descriptor reads, and correct color wrap behavior on firmware completion queues.
