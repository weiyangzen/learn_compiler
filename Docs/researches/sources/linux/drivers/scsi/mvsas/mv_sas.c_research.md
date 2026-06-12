# Research: sources/linux/drivers/scsi/mvsas/mv_sas.c

## Purpose
Implements the core Marvell `mvsas` libsas low-level driver behavior for task submission, protocol-specific command frame construction, SAS/SATA device tracking, PHY/port event handling, task management, and RX completion processing for 88SE64xx/88SE94xx-class controllers.

## Important APIs/Data Structures
Primary exported entry points are `mvs_phy_control`, `mvs_scan_start`, `mvs_scan_finished`, `mvs_queue_command`, `mvs_abort_task`, `mvs_port_formed`, `mvs_port_deformed`, `mvs_dev_found`, `mvs_dev_gone`, `mvs_lu_reset`, `mvs_I_T_nexus_reset`, `mvs_query_task`, `mvs_slot_complete`, `mvs_release_task`, `mvs_do_release_task`, `mvs_int_port`, `mvs_update_phyinfo`, `mvs_int_rx`, `mvs_find_dev_by_reg_set`, and `mvs_gpio_write`. The central runtime objects are `struct mvs_info`, `struct mvs_device`, `struct mvs_phy`, `struct mvs_port`, `struct mvs_slot_info`, and `struct mvs_task_exec_info`; they are defined in `mv_sas.h` and populated/consumed here. Hardware-specific behavior is mediated through `MVS_CHIP_DISP`, especially ring delivery, PRD construction, register-set allocation, PHY control, port IRQ access, and chip errata hooks.

## Control Flow
Command submission enters at `mvs_queue_command`, locks `mvi->lock`, and calls `mvs_task_prep`. Preparation validates the libsas `domain_device`, maps non-ATA scatterlists, chooses a blk-mq tag or reserved driver tag, allocates a per-slot DMA buffer, and dispatches to `mvs_task_prep_smp`, `mvs_task_prep_ssp`, or `mvs_task_prep_ata`. Each protocol helper lays out the command table, open address frame, PRD table, status buffer, slot header, and TX ring entry; successful prep links the slot to the port list and advances `tx_prod`, then `start_delivery` notifies hardware.

Completion flows through `mvs_int_rx`, which consumes RX descriptors and calls `mvs_slot_complete` for done/error descriptors. `mvs_slot_complete` marks the `sas_task` done, decodes SSP/SMP/SATA status, handles aborted and PHY-down cases, unmaps DMA, frees the slot buffer and reserved tag, updates running request counts, releases SATA register sets when idle, drops the HBA lock around `task_done`, and reacquires it before returning.

Device and link events are split between immediate IRQ-side state capture and delayed libsas notifications. `mvs_int_port` reads and clears per-PHY interrupt status, handles plug-out, COMWAKE/signature FIS, SAS identify completion, broadcast change, and reset/tuning paths, then schedules `mvs_work_queue` through `mvs_handle_event` for delayed plug or expander broadcast handling. `mvs_update_phyinfo` updates identify data and attached protocol state; `mvs_port_notify_formed` and `mvs_port_notify_deformed` bind or release local port state.

## Dependencies
Depends on libsas task/device/port APIs, SAS ATA helpers, SCSI request tags, Linux DMA mapping and DMA pools, scatterlists, timers, delayed work, spinlocks, PCI/device logging, and register/descriptor definitions from `mv_defs.h` and `mv_sas.h`. It relies on chip-specific dispatch implementations such as the 64xx and 94xx backends for all hardware register access and PRD formatting.

## Integration Points
This file is the protocol engine behind the `mvsas` host adapter glue declared in `mv_sas.h`. It integrates upward with libsas through queue, PHY control, discovery, task-management, and event callbacks, and downward with chip backends through `struct mvs_dispatch`. SATA/STP handling integrates with libata through `sas_task` ATA fields and NCQ tags. GPIO writes are forwarded through an optional dispatch callback.

## Risks
The lock choreography in `mvs_slot_complete` is sensitive because it drops `mvi->lock` around `task_done` while completion cleanup must remain balanced. DMA mapping differs for ATA versus SSP/SMP, so error paths must preserve matching unmap/free behavior. SATA register-set lifetime is tied to `running_req`; leaks or early frees can break STP devices. Hotplug handling mixes immediate resets, delayed work, timers, and libsas notifications, creating race risk around disappearing ports and tasks. The task tag space combines reserved driver tags and request tags, so bounds and ownership must stay consistent with `MVS_RSVD_SLOTS` and chip slot width.

## Test/Build Signals
Build coverage needs `CONFIG_SCSI_MVSAS` with libsas and SAS ATA support. Useful runtime signals include successful SAS/SATA discovery, SMP expander traffic, SSP reads/writes, SATA NCQ and non-NCQ I/O, hotplug plug-in/plug-out, broadcast change handling, LU/I_T nexus reset recovery, aborts on outstanding SSP and SATA tasks, and interrupt completion under coalescing. Error-path testing should exercise DMA-map failure, queue-full tag allocation, PHY-down completion, RX error descriptors, and delayed signature-FIS timeout.
