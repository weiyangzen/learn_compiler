# Research: sources/linux/drivers/scsi/qla2xxx/qla_attr.c

## Purpose

`qla_attr.c` implements the qla2xxx driver's external management and Fibre Channel transport surfaces. It provides binary sysfs files for firmware dumps, NVRAM/VPD/flash access, SFP and reset operations; regular host attributes for firmware, adapter, link, diagnostics, speed, beacon, target/initiator mode, and statistics; and `fc_function_template` callbacks for host/rport/starget metadata, NPIV vport management, BSG dispatch, and FC statistics.

## Important APIs/Data Structures

- Binary sysfs attributes: `fw_dump`, `nvram`, `optrom`, `optrom_ctl`, `vpd`, `sfp`, `reset`, `issue_logo`, `xgmac_stats`, and `dcbx_tlv`.
- Sysfs lifecycle functions: `qla2x00_alloc_sysfs_attr()` and `qla2x00_free_sysfs_attr()`.
- Host attributes are collected in `qla2x00_host_attrs[]` and exposed through `qla2x00_host_groups[]`.
- Attribute handlers expose adapter identity and state: firmware version, serial number, ISP ID/name, model, PCI info, link state, ZIO settings, beacon state/config, option ROM versions, firmware state, thermal temperature, port speed, MPI state, and diagnostic counters.
- Initiator/target mode management centers on `qlini_mode_show/store`, `qla_set_ini_mode()`, `ql2xexchoffld`, and `ql2xiniexchg`.
- FC transport callbacks include host port ID/speed/type/state, starget node/port identifiers, rport loss timeout, rport cleanup, LIP issue, statistics retrieval/reset, symbolic/fabric names, and NPIV vport create/delete/disable.
- `qla2xxx_transport_functions` and `qla2xxx_transport_vport_functions` bind the driver to the FC transport class and route BSG requests to `qla24xx_bsg_request()` and timeouts to `qla24xx_bsg_timeout()`.

## Control Flow

- Binary sysfs reads and writes derive `scsi_qla_host_t` from the sysfs kobject, check capabilities or adapter state, then serialize flash/NVRAM/dump access with `ha->optrom_mutex`.
- `fw_dump` write commands select actions by numeric command: clear or expose firmware, MCTP, or MPI dumps; allocate dump memory; trigger system errors/resets; and request MPI dumps on supported adapters.
- `nvram`, `vpd`, `optrom`, and `optrom_ctl` implement staged read/write flows: validate privileges and region bounds, allocate buffers where needed, call `ha->isp_ops` methods, and reset state afterward.
- Reset and beacon operations parse user input, check chip/reset/port isolation state, and call adapter operations while blocking/unblocking SCSI requests where appropriate.
- Regular host attributes are mostly show/store helpers that read cached driver state or call mailbox/firmware helpers; write paths often update driver fields and schedule ISP abort/reset work when hardware settings must take effect.
- FC transport callbacks translate driver state into FC class fields, manage rport lifetime, retrieve/reset statistics, and create/delete/disable NPIV vports through qla2xxx virtual host and queue-pair helpers.
- `qla2x00_init_host_attr()` initializes FC host attributes from adapter capabilities at host setup time.

## Dependencies

- Local includes: `qla_def.h` and `qla_target.h`.
- Kernel facilities: sysfs binary attributes, device attributes, SCSI host objects, FC transport class, PCI channel state, DMA coherent allocation, mutexes, atomics, completion/timer state, vmalloc/vfree, and capability checks.
- Driver dependencies are called through unresolved helpers and operation tables such as `ha->isp_ops`, `qla2x00_*`, `qla24xx_*`, `qla26xx_*`, `qla82xx_*`, `qla8044_*`, `qlt_*`, `qla_nvme_delete()`, `qla_edb_stop()`, and `qla_enode_stop()`.
- Capability macros such as `IS_FWI2_CAPABLE`, `IS_QLA27XX`, `IS_QLA28XX`, `IS_CNA_CAPABLE`, `IS_P3P_TYPE`, and similar gates decide which attributes and operations are meaningful.

## Integration Points

- Sysfs integration is through `host->shost_gendev.kobj` and the attribute group returned by `qla2x00_host_groups`.
- FC transport integration is through the two `struct fc_function_template` instances exported from this file.
- BSG integration is wired here by assigning `.bsg_request` and `.bsg_timeout`, while the implementation lives in `qla_bsg.c`.
- NPIV integration is handled through `fc_vport` callbacks, `scsi_add_host_with_dma()`, FC host attribute initialization, queue-pair selection, target setup, and teardown paths.
- SCSI error-handling and reset integration appears in calls that block requests, schedule ISP aborts, wait for chip reset, terminate rport I/O, and issue loop resets.
- Firmware/flash integration is mediated through `ha->isp_ops` methods for optrom, NVRAM, firmware state, beacon, data rate, and dump operations.

## Risks

- Many sysfs writes can alter persistent flash/NVRAM or force adapter resets; privilege, offset, size, state, and region validation are safety-critical.
- `optrom_state` and `optrom_buffer` are shared staging state, so every allocation/error path must restore `QLA_SWAITING` and free memory correctly.
- Several flows return `0` rather than a negative error for permission or chip-down cases, which can make user-space failure diagnosis ambiguous.
- The NVRAM write path contains a duplicated `return -EAGAIN;` after an HBA-online failure, leaving unreachable code.
- The VPD read path performs a flash read under `optrom_mutex` and then repeats a read after unlocking before the common read-buffer return, which is a concurrency and duplication risk.
- Vport deletion waits while `LOOP_RESYNC_ACTIVE` is set; if that condition does not clear, teardown can stall.
- Rport and vport callbacks manipulate shared FC port pointers under mixed locking and async deletion paths; stale pointers and state races are the main correctness risks.

## Test/Build Signals

- Build signals: this file must compile into `qla_attr.o`, resolve the FC transport template fields, and find all referenced qla2xxx helper symbols in the composite driver.
- Sysfs signals: expected binary files and host attributes appear only for supported adapter capability combinations, and unsupported hardware should return blank output or errors as coded.
- Flash/NVRAM/VPD tests should cover privilege failure, nonzero offsets, invalid sizes, chip-down/PCI-offline handling, successful staged reads/writes, and cleanup after failed allocation.
- Transport tests should cover host attribute reads, rport loss-timeout updates, dev-loss callback cleanup, LIP issuance, FC statistics reset/read, and NPIV create/disable/delete.
- Reset-related tests should verify SCSI request blocking/unblocking and DPC reset scheduling around sysfs-triggered reset paths.

