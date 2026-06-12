# Research: sources/linux/include/uapi/scsi/scsi_bsg_mpi3mr.h

## Purpose
This header defines the Broadcom MPI3 storage-controller BSG UAPI. It exposes driver-specific management commands, MPI passthrough buffer descriptors, adapter information, diagnostic buffer control, log/PEL controls, NVMe encapsulation, and SCSI task-management message layouts.

## Important APIs and Data Structures
Command selection starts with `enum command` (`MPI3MR_DRV_CMD`, `MPI3MR_MPT_CMD`) and driver opcodes such as `MPI3MR_DRVBSG_OPCODE_ADPINFO`, `ADPRESET`, `ALLTGTDEVINFO`, `GETCHGCNT`, `LOGDATAENABLE`, `PELENABLE`, `GETLOGDATA`, and host diagnostic buffer operations. Adapter and inventory structures include `mpi3_driver_info_layout`, `mpi3mr_bsg_in_adpinfo`, `mpi3mr_bsg_adp_reset`, `mpi3mr_change_count`, `mpi3mr_device_map_info`, and `mpi3mr_all_tgt_info`.

Diagnostic/logging structures include `mpi3mr_logdata_enable`, `mpi3mr_bsg_out_pel_enable`, `mpi3mr_logdata_entry`, `mpi3mr_bsg_in_log_data`, `mpi3mr_hdb_entry`, `mpi3mr_bsg_in_hdb_status`, and HDB control payloads. Generic BSG wrappers are `mpi3mr_bsg_drv_cmd`, `mpi3mr_buf_entry`, `mpi3mr_buf_entry_list`, `mpi3mr_bsg_mptcmd`, and `mpi3mr_bsg_packet`. Passthrough message layouts include `mpi3_nvme_encapsulated_request`, `mpi3_nvme_encapsulated_error_reply`, `mpi3_scsi_task_mgmt_request`, and `mpi3_scsi_task_mgmt_reply`.

## Control Flow
Userspace builds an `mpi3mr_bsg_packet`, selects driver-command or MPT-passthrough mode, and supplies buffer descriptors for command, data-in, data-out, MPI reply, or error response buffers. The driver dispatches by command type and opcode/function, fills response payloads such as adapter info, target maps, log entries, or passthrough replies, and reports completion through the BSG infrastructure.

## Dependencies
It includes `linux/types.h`. Unlike the FC headers, most multi-byte wire fields in MPI message structures use little-endian `__le16` and `__le32`, reflecting controller firmware protocol rather than network byte order.

## Integration Points
The header integrates with the `mpi3mr` SCSI host driver and BSG device nodes for management applications. It connects user-management tools to controller firmware capabilities including RAID management, SAS/SCSI/SMP passthrough, NVMe encapsulation, persistent event log control, and host diagnostic buffer lifecycle operations.

## Risks
This is a firmware-facing ABI with many variable-length arrays expressed as `[1]` or flexible arrays; buffer length validation is essential. Endianness differs by structure family: management wrappers use native `__u*` in some places while firmware messages use `__le*`. Bitfields in `mpi3mr_bsg_in_adpinfo` are compiler-layout-sensitive and are risky across ABI boundaries. Device reset and diagnostic commands can be disruptive and need privilege and timeout handling.

## Test and Build Signals
Build checks should compile userspace includes and verify no structure padding surprises for BSG wrappers. Runtime tests should query adapter info, topology change count, target map sizing, logdata/HDB status, and a harmless passthrough command. Negative tests should cover short buffers, unknown opcodes, unsupported buffer types, and timeout paths.
