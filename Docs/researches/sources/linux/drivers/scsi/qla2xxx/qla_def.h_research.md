# Research: sources/linux/drivers/scsi/qla2xxx/qla_def.h

## Purpose

`qla_def.h` is the central shared definition header for the qla2xxx Fibre Channel driver. It collects kernel/SCSI includes, driver identity constants, FC address types, register access wrappers, mailbox constants, command and request structures, MMIO register maps, adapter capability predicates, host/hardware state structures, status codes, and many feature-specific flags. In this subset it is the main dependency for `qla_dbg.c` and `qla_dbg.h`.

## Important APIs and Data Structures

- FC addressing types: `be_id_t`, `le_id_t`, and `port_id_t` model 24-bit Fibre Channel IDs in endian-specific layouts. Inline converters include `be_id_to_le`, `le_id_to_be`, `be_to_port_id`, and `port_id_to_be_id`.
- Register access wrappers: `rd_reg_byte`, `rd_reg_word`, `rd_reg_dword`, relaxed variants, and `wrt_reg_byte/word/dword` wrap Linux MMIO primitives.
- Generic bit/word helpers: `BIT_0` through `BIT_31`, `LSB`, `MSB`, `LSW`, `MSW`, `LSD`, `MSD`, and `make_handle`.
- Queue and command constants define request/response queue sizes, Fibre Channel target limits, loop IDs, timeout values, and exchange limits.
- `srb_t` and related structures (`srb_cmd`, `srb_iocb`, `ct_arg`, `tmf_arg`, `bsg_cmd`) describe SCSI, ELS, CT, NVMe, mailbox IOCB, task-management, abort, and vendor-passthrough command contexts.
- Register maps include `struct device_reg_2xxx`, `struct device_reg_25xxmq`, `struct device_reg_fx00`, and the `device_reg_t` union that overlays register families.
- Register-selection macros include `MAILBOX_REG`, `RD_MAILBOX_REG`, `WRT_MAILBOX_REG`, `ISP_REQ_Q_IN`, `ISP_REQ_Q_OUT`, `ISP_RSP_Q_IN`, `ISP_RSP_Q_OUT`, and `FB_CMD_REG`.
- Mailbox command structures are `mbx_cmd_t` and `struct mbx_cmd_32`; status constants include `MBS_COMMAND_COMPLETE`, `MBS_INVALID_COMMAND`, `MBS_*` async and mailbox values, and driver-normalized `QLA_*` return codes.
- `struct qla_hw_data` is the physical adapter state. It owns PCI/MMIO bases, hardware lock, queues, feature flags, firmware metadata, dump buffers, offload buffers, topology state, target/NVMe/EDIF state, and many adapter-wide counters and work structures.
- `scsi_qla_host_t` is the per SCSI host or virtual port state. It owns loop state, DPC flags, FC/NVMe identity, vport state, work lists, target lists, statistics, and a back pointer to `qla_hw_data`.
- Device ID and capability macros classify adapter families: `IS_QLA2100`, `IS_QLA23XX`, `IS_QLA24XX`, `IS_QLA25XX`, `IS_QLA81XX`, `IS_QLA83XX`, `IS_QLA27XX`, `IS_QLA28XX`, `IS_FWI2_CAPABLE`, `IS_MQUE_CAPABLE`, `IS_EXLOGIN_OFFLD_CAPABLE`, `IS_EXCHG_OFFLD_CAPABLE`, and others.

## Control Flow

As a header, `qla_def.h` mostly defines the state machine vocabulary used elsewhere rather than executing complex logic. Its inline functions and macros guide runtime dispatch. Register macros select 2100/2200 versus 2300+ mailbox and queue pointer locations; capability macros use `ha->isp_type`, `ha->device_type`, firmware attributes, and feature flags to select generation-specific behavior.

For command flow, `srb_t` is the common request carrier. Its `type` selects the active union member in `srb_iocb` or the SCSI/Bsg command payload; completion function pointers (`done`, `free`, `put_fn`, `async_done`) let the owning subsystem finish the request. DPC and loop-state bits in `scsi_qla_host_t` define asynchronous recovery, rescan, login, target, and reset work that other modules schedule.

For hardware control flow, `struct qla_hw_data` centralizes locks, MMIO base pointers, queue maps, mailbox flags, firmware state, and feature flags. Code such as `qla_dbg.c` relies on these fields to decide which register map to use, which dump layout to fill, how many queues exist, and whether optional offload dumps are available.

## Dependencies

- Pulls in Linux core headers for PCI, DMA, memory pools, spinlocks, completions, interrupts, workqueues, firmware loading, mutexes, and btrees.
- Pulls in SCSI mid-layer and FC transport headers including `scsi_host`, `scsi_device`, `scsi_cmnd`, `scsi_transport_fc`, `scsi_bsg_fc`, and UAPI FC ELS definitions.
- Includes qla2xxx-specific headers `qla_bsg.h`, `qla_dsd.h`, `qla_nx.h`, `qla_nx2.h`, `qla_nvme.h`, and `qla_settings.h`.
- Depends on many structures declared in other qla2xxx headers, including firmware IOCB structures, target-mode types, queue types, NVMe types, EDIF/security types, and adapter reset templates.
- Provides definitions consumed by `qla_dbg.h` and `qla_dbg.c`, especially `struct qla_hw_data`, `scsi_qla_host_t`, register maps, mailbox constants, and adapter predicates.

## Integration Points

- Every qla2xxx driver module that manipulates adapter state, queues, FC ports, mailbox commands, or debug/dump behavior depends on this header.
- `qla_dbg.c` uses the MMIO wrappers, register maps, mailbox constants, `qla_hw_data` fields, queue maps, dump status bits, and capability macros defined here.
- Probe and PCI ID handling code maps PCI device IDs into `isp_type` and `device_type`, which drive nearly all generation-specific code paths through the `IS_QLA*` macros.
- SCSI, FC transport, BSG, NVMe/FC, target mode, and EDIF integrations share `scsi_qla_host_t`, `srb_t`, FC port types, state bits, and completion callbacks.
- Debugfs-related macros `QLA_DFS_DEFINE_DENTRY` and `QLA_DFS_ROOT_DEFINE_DENTRY` standardize debugfs dentry declarations.

## Risks

- This header is very broad; a small change can alter behavior across probe, mailbox, interrupt, SCSI, NVMe, target, debug, and recovery paths.
- Register map structures must exactly match hardware offsets. Padding, packing, endian types, or field movement can cause wrong MMIO access.
- Capability macros combine physical device type, firmware features, and runtime flags. Incorrect classification can route code into an incompatible register or firmware path.
- Several bit definitions duplicate names and values from Linux common macros; consistency is important because this driver uses its local `BIT_n` constants throughout.
- `struct qla_hw_data` and `scsi_qla_host_t` are large shared state containers; lock ownership and lifetime assumptions are spread across modules.
- The header exposes many trailing arrays, packed register views, and union overlays that require careful allocation and alignment discipline.

## Test and Build Signals

- Full qla2xxx compile coverage is the first signal because this header affects nearly every translation unit.
- Sparse is important for `__iomem`, endian annotations, and forced casts around MMIO and firmware dump storage.
- Hardware smoke tests should cover at least one old 2xxx family and one FWI2/newer family because many macros branch by adapter generation.
- Queue, mailbox, and firmware dump tests should verify `MAILBOX_REG`, queue pointer macros, and `IS_QLA*` dispatch select the expected register layout.
- Static checks for struct offsets and sizes are valuable for register maps and dump-related shared structures.
- Runtime regressions would likely appear as mailbox timeouts, bad queue pointer updates, wrong link/loop state transitions, dump failures, or SCSI/NVMe completion errors.
