# Research: sources/linux/drivers/scsi/qla2xxx/qla_gbl.h

## Purpose

`qla_gbl.h` is the qla2xxx driver's global declaration hub. It publishes cross-file function prototypes, global module parameters, templates, caches, and feature-specific entry points used by initialization, discovery, SCSI I/O, BSG, mailbox, interrupt, firmware dump, target mode, NVMe, EDIF, debugfs, queue management, and chip-family-specific code.

## Important APIs/Data Structures

- Adapter lifecycle declarations cover PCI config, chip reset/diagnostics, ring setup, adapter reset, NVRAM config, RISC firmware loading, initialization, and shutdown-like cleanup.
- Discovery/session declarations include loop resync, fabric login, async login/logout/PRLI/ADISC/GFFID/GPNID/GPSC, FC port lookup/update, relogin work, and session deletion.
- I/O declarations include IOCB allocation, SCSI start paths, marker issuing, scatter-gather/DIF builders, async SRB setup, handle allocation, BSG completion/free helpers, and queue pair creation/deletion.
- Mailbox/firmware declarations include command submission, port database reads, resource count queries, flash/NVRAM/optrom access, firmware dumps, minidumps, and register access.
- Feature sections expose debugfs, EDIF, target-mode, NVMe, stats, buffer-pool, and multiple hardware-family operations.
- Global variables declare module parameters such as login timeouts, DIF, NVMe, security enablement, firmware loading, extended logging, IOCB limit enforcement, and queue counts.

## Control Flow

The header itself has no executable control flow. Its structure reflects driver layering: low-level hardware and init functions are declared first, followed by async discovery/workqueue APIs, globals/module parameters, DPC/timer and queue paths, mailbox/interrupt handlers, flash/fabric/sysfs/debugfs sections, chip-family-specific blocks, BSG functions, target-mode hooks, NVMe hooks, EDIF hooks, and stats/buffer helpers. Source files include this header to call across those layers without circular local declarations.

## Dependencies

The declarations depend on qla core typedefs and structures such as `scsi_qla_host_t`, `struct qla_hw_data`, `fc_port_t`, `srb_t`, `struct qla_qpair`, `struct req_que`, `struct rsp_que`, mailbox command types, firmware IOCB types, BSG jobs, SCSI host templates, and Fibre Channel transport templates. Those are supplied by the driver's main definition headers and Linux SCSI/FC headers.

## Integration Points

This file is the integration contract between qla2xxx compilation units. For the files in this work item, it declares `qla2x00_dfs_setup/remove/create_rport/remove_rport`, EDIF APIs such as `qla_edif_app_mgmt()`, `qla_edif_process_els()`, `qla24xx_sadb_update()`, `qla28xx_start_scsi_edif()`, SA IOCB builders/completions, doorbell/enode helpers, and supporting helpers that `qla_dfs.c` and `qla_edif.c` call.

## Risks

As a broad declaration hub, mismatched prototypes can silently break ABI between source files or produce subtle calling convention bugs. Adding declarations without ownership discipline can increase coupling and make feature dependencies hard to reason about. Global module parameters declared here influence many paths, so configuration changes can alter discovery, I/O, debug, EDIF, NVMe, and firmware behavior across the driver.

## Test/Build Signals

The primary signal is full qla2xxx compilation with warnings enabled, since prototype drift is caught here. Link success verifies that every declared external used by this subset has a definition in the driver. Runtime validation is indirect: probe, discovery, I/O, BSG, debugfs, EDIF, target, NVMe, and firmware dump paths all depend on these declarations matching their implementations.
