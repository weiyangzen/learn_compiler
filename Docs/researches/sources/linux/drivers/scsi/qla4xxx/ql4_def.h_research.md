# Research: sources/linux/drivers/scsi/qla4xxx/ql4_def.h

## Purpose
This is the central qla4xxx iSCSI HBA driver definition header. It gathers kernel/SCSI/iSCSI includes, hardware IDs, common constants, command/session/database structures, operation vectors, host-adapter state, helper predicates, lock wrappers, and shared prototypes.

## Important APIs/data structures
Major structures include `qla4xxx_cmd_priv`, `srb`, `mrb`, `aen`, `ql4_aen_log`, `ddb_entry`, `qla_ddb_index`, `ql4_tuple_ddb`, `qla4_work_evt`, `ql82xx_hw_data`, `qla4_8xxx_legacy_intr_set`, `isp_operations`, `ql4_mdump_size_table`, `ipaddress_config`, CHAP/boot-session formats, `scsi_qla_host`, `ql4_task_data`, `qla_endpoint`, and `qla_conn`. Inline helpers identify adapter families, adapter online state, register windows, semaphore locations, flash/NVRAM/driver locks, reset-active state, and direct 8xxx register access.

## Control flow
The header's executable behavior is limited to inline helpers. Most driver control flow is encoded through `scsi_qla_host` flags and `dpc_flags`, plus the `isp_operations` function table. Runtime paths test adapter family, online/link/loopback status, reset state, and invoke the appropriate hardware-specific operations through `ha->isp_ops`.

## Dependencies
It depends on Linux PCI, DMA, workqueue, interrupt, mutex, bsg, vmalloc, TCP, SCSI core, SCSI transport, iSCSI transport, iSCSI BSG, netlink, and libiscsi headers. It includes driver-local debug, 82xx, firmware, NVRAM, and 83xx headers. Many structure fields are populated by other qla4xxx source files in the same driver.

## Integration points
Every qla4xxx implementation file uses this header. The `scsi_qla_host` object is the integration hub for PCI probe, SCSI host registration, request/response rings, mailbox commands, firmware state, DDB/session maps, workqueues, timers, sysfs attributes, BSG operations, firmware dumps, CHAP/boot data, and 82xx/83xx reset support.

## Risks
The header has broad blast radius: changing constants, flags, structure layout, or inline helper semantics affects most qla4xxx paths. `scsi_qla_host` mixes state protected by different locks, completions, timers, and workqueues. Hardware-family predicates gate many register accesses; wrong classification can access invalid MMIO layouts. Several macros perform assignments or string selection and must be used carefully.

## Test/build signals
Build signals are full qla4xxx compilation across all object files and no missing declarations. Runtime signals include successful probe of supported PCI IDs, SCSI/iSCSI transport registration, mailbox commands, queue I/O, DDB session recovery, sysfs/BSG operation, adapter reset recovery, and correct behavior on 40xx, 8022, 8032, and 8042 family branches.
