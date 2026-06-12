# Research: sources/linux/drivers/scsi/lpfc/lpfc_init.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1be0001a534c_0001: lines 1-8854
- chunk_a06106bc4cb8_0002: lines 8855-15820

## Synthesized Findings

### chunk_1be0001a534c_0001 lines 1-8854

# Chunk Research: chunk_1be0001a534c_0001

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_init.c`
Line range: 1-8854

## Scope

This chunk is the opening 8,854 lines of the Broadcom/Emulex `lpfc` Fibre Channel HBA initialization source. It includes module-level includes, early static globals, forward declarations, SLI-3/SLI-4 initialization and teardown helpers, heartbeat/error/link event handling, VPD/model parsing, vport and SCSI host creation, SGL/IO buffer allocation, congestion management timers, SLI-4 async event processing, PCI/SR-IOV helpers, driver resource setup/unset, IOCB/SGL list management, and the start of RPI header initialization.

The range ends inside `lpfc_sli4_init_rpi_hdrs()` immediately after creating the first `rpi_hdr`; the remainder of that function and all later probe/remove/module registration code are outside this requested chunk.

## APIs And Data Defined

- File-scope state includes `lpfc_cpuhp_state`, `lpfc_present_cpu`, `lpfc_pldv_detect`, SCSI transport template pointers, and `lpfc_hba_index` IDR state.
- Public or externally visible initialization APIs in this range include `lpfc_config_port_prep`, `lpfc_config_port_post`, `lpfc_hba_init_link_fc_topology`, `lpfc_hba_down_prep`, `lpfc_hba_down_post`, `lpfc_handle_eratt`, `lpfc_handle_latt`, `lpfc_parse_vpd`, `lpfc_sli3_post_buffer`, `lpfc_hba_init`, `lpfc_cleanup`, `lpfc_online`, `lpfc_offline_prep`, `lpfc_offline`, `lpfc_io_free`, SLI-4 SGL update helpers, `lpfc_create_port`, `destroy_port`, `lpfc_get_instance`, host attribute setup, SLI-4 async event processors, `lpfc_api_table_setup`, PCI reset/SR-IOV helpers, driver resource setup APIs, IOCB/SGL list alloc/free helpers, and `lpfc_sli4_init_rpi_hdrs`.
- Static helpers in this range handle mailbox completions, heartbeat timers, receive buffer posting, VPD filling, model description derivation, SLI-3/SLI-4 down-post cleanup, management IO blocking, multi-XRI pool creation/destruction, port stop routines, FCF rediscovery timers, VMID polling, SLI-4 link/FIP/SLI/DCBX/GRP5 async events, congestion parameter parsing, and init API jump-table setup.
- Device-family dispatch is built through function pointers in `struct lpfc_hba`: `lpfc_init_api_table_setup()` selects SLI-3 (`LPFC_PCI_DEV_LP`) versus SLI-4 (`LPFC_PCI_DEV_OC`) implementations for down-post, error-attention handling, and port stop behavior.
- The chunk allocates and initializes major host resources: mailbox pools through external helpers, IOCB objects and iotags, SLI-3 rings, SLI-4 workqueues, DMA pools, SGL lists, active SGL array, CQ event pools, CPU/EQ mapping arrays, per-CPU interrupt/congestion stats, FCF round-robin bitmaps, VMID tables, timers, work items, and vport `Scsi_Host` instances.

## Control Flow

- Cold initialization starts with PCI/device setup outside this chunk, then calls the appropriate driver resource setup path. `lpfc_sli_driver_resource_setup()` initializes SLI-3 resources, while `lpfc_sli4_driver_resource_setup()` performs SLI-4 POST/status checks, workqueue/timer/list setup, memory allocation, PCI function reset, bootstrap mailbox/endian/config reads, NVMET detection, SLI-4 parameter reads, DMA pool sizing, queue verification, CQ event pool creation, SGL list setup, RPI header setup, FCF bitmap allocation, CPU/EQ mapping allocation, and optional SR-IOV enablement.
- Port configuration is split around the firmware CONFIG_PORT mailbox. `lpfc_config_port_prep()` reads adapter revision/VPD/WWN data and prepares HBA identity state. `lpfc_config_port_post()` reads service parameters/configuration, updates FC host WWNs, derives serial/model data, posts receive buffers for older SLI paths, enables interrupts, starts heartbeat/error timers, optionally initializes or downs the link, enables async events, and requests option ROM data.
- Link initialization flows through `lpfc_hba_init_link()` and `lpfc_hba_init_link_fc_topology()`, which validate requested link speed against link module type bits, build an INIT_LINK mailbox, issue it synchronously or asynchronously, and update suppress-link-up state.
- Offline/reset handling is staged. `lpfc_offline_prep()` blocks management IO, marks link down, clears VPI/VFI/RPI state across vports and nodes, shuts down mailbox queues, and flushes workqueues. `lpfc_offline()` stops timers/ports, destroys NVME/NVMET transport registrations, brings the SLI layer down, marks vports offline, removes CPU hotplug state when appropriate, and tears down multi-XRI pools. `lpfc_online()` reverses this by setting up the SLI layer, clearing offline flags, recreating NVME local ports, restoring VPI-related flags, creating multi-XRI pools, and adding CPU hotplug state.
- Error-attention flow dispatches through `lpfc_handle_eratt()`. The SLI-3 path distinguishes deferred errors, FFER6/FFER8 link reestablishment/zeroization, critical temperature, and unrecoverable adapter errors. The SLI-4 path reads interface-type-specific status/error registers, handles over-temperature, firmware update/debug/provisioning cases, recoverable UE status, function reset, and fallback offline handling.
- Heartbeat and periodic work is split between timer callbacks and worker-thread handlers. Timers set event bits or queue delayed work; worker-side handlers issue heartbeat mailboxes, reclaim stale ELS buffers, update FDMI/sequence state on vports, rebalance XRI pools, tune EQ delay, toggle queue polling mode from CPU idle stats, and perform congestion management accounting.
- SLI-4 async event processing drains `sp_asynce_work_queue`, switches on ACQE trailer code, and routes to link, FCoE/FIP, DCBX, GRP5 logical-speed, FC link, and SLI internal event handlers. Several async events issue additional mailbox operations or invoke discovery state machines.
- Resource cleanup follows reverse-order unwinds. SLI-4 setup has labeled error exits that destroy later resources before earlier ones, while SLI-4 unset frees per-CPU stats, CPU maps, RPI headers, FCF bitmaps, SGL lists, CQ event pools, resource identifiers, bootstrap mailbox memory, SLI memory, and FCF connection records.

## State And Data Effects

- `phba->link_state`, `hba_flag`, `bit_flags`, `sli.sli_flag`, interrupt mode, `work_ha`, `work_hs`, `work_status`, over-temperature state, `last_completion_time`, and heartbeat flags are central mutable HBA state in this chunk.
- VPD and identity state populated here includes `phba->vpd`, `wwnn`, `wwpn`, `SerialNumber`, `ModelName`, `ModelDesc`, `ProgramType`, `Port`, `OptionROMVersion`, FA-WWN flags, and FC host node/port names.
- Vport state effects include `fc_flag`, `load_flag`, `vpi_state`, VMID tables/bitmaps, node lists, work events, discovery timers, NPIV/physical port type, and SCSI host queue geometry.
- SLI-4 queue/resource state includes `sli4_hba` link state, CPU/EQ maps, EQ delay stats, CQ event pools, SGL lists, active SGL array, RPI/XRI/VFI/VPI extent lists, FCF flags/event tags, NVMET context lists, abort lists, IO buffer lists, and multi-XRI public/private pools.
- Congestion management state includes firmware CMF parameters, registered congestion info buffers and CRCs, warning/alarm counters, per-CPU byte/latency counters, rx monitor samples, CMF timers, active mode transitions, and EDC/FPIN signaling registration decisions.
- Hardware effects are mostly through mailbox commands, MMIO register reads/writes, DMA pool allocation, interrupt enable/disable paths, PCI reset/SR-IOV calls, and SCSI/FC/NVME transport registration or notification APIs.

## Dependencies

- Kernel infrastructure: PCI core, DMA pools/mapping, mempools, timers/hrtimers, kthreads, workqueues, IDR, percpu allocation, cpumasks/CPU hotplug, spinlocks, lists, firmware and crash-dump helpers.
- SCSI/FC transport dependencies: `scsi_host_alloc`, `scsi_add_host_with_dma`, `fc_host_*` attributes, `fc_host_post_vendor_event`, `fc_remove_host`, `scsi_remove_host`, SCSI host templates, and FC transport templates.
- LPFC internal modules supply most behavior invoked here: SLI mailbox/IOCB issue paths, SLI4 queue/resource helpers, discovery state machine, ELS/FDMI/FIP/FCF helpers, NVME/NVMET transport helpers, VMID helpers, BlockGuard setup, debugfs, logging, mailbox builders, config parameter readers, resource identifier allocators, and CPU hotplug helpers.
- Hardware contract dependencies include SLI-3 host attention/control registers, SLI-4 interface/status/error/semaphore registers, mailbox opcodes such as READ_REV/READ_CONFIG/READ_SPARM/INIT_LINK/DOWN_LINK/GET_SLI4_PARAMETERS/read-object, and ACQE trailer/event formats.
- Configuration is driven by module parameters read through `lpfc_get_cfgparam()` and globals such as `lpfc_enable_nvmet`, `lpfc_no_hba_reset`, SR-IOV settings, link speed/topology, FC4 enablement, VMID options, heartbeat, polling, CMF, XPSGL, and XRI rebalancing.

## Risks And Invariants

- Lock ordering is important. The chunk mixes `hbalock`, per-ring locks, SGL locks, IO buffer list locks, vport work locks, host locks, and per-pool locks; several routines intentionally use nested locks around shared SLI-4 lists.
- Mailbox ownership must match issue mode. Polling paths often free `LPFC_MBOXQ_t` directly, while nowait paths rely on completion handlers. Error paths carefully free or avoid freeing based on `MBX_BUSY`, `MBX_SUCCESS`, and `MBX_POLL`.
- Resource setup/unset order is a major invariant. SLI-4 setup allocates workqueue, memory, bootstrap mailbox, DMA pools, CQ pool, SGL/RPI/FCF/CPU/per-CPU resources in sequence; failure labels must remain aligned with that order to avoid leaks or double frees.
- Link and offline flags gate many paths. Calling online/offline/reset routines while `FC_OFFLINE_MODE`, `FC_UNLOADING`, `HBA_PCI_ERR`, `LPFC_SLI_ACTIVE`, or `LPFC_SLI_MBOX_ACTIVE` has unexpected state can change whether IO is flushed, mailbox queues are waited on, or management IO is unblocked.
- SGL/XRI accounting must stay consistent. `els_xri_cnt`, `nvmet_xri_cnt`, `io_xri_cnt`, `io_xri_max`, active SGL arrays, XRI tag allocation, and post/replenish lists are updated across reset and resource-change paths.
- The SLI-4 async event path assumes queued `struct lpfc_cq_event` entries contain the ACQE variant selected by trailer code and returns each event to the CQ event pool exactly once.
- VPD parsing and model description filling assume valid VPD tag lengths; malformed data can affect adapter identity strings, though length limits are applied for destination buffers.
- Congestion management timers update shared statistics and can unblock IO through workqueue callbacks. Mode transitions must coordinate timer state, EDC signaling, and `cmf_stop_io`/`cmf_bw_wait`.
- This range includes old SLI-3 and newer SLI-4 code paths in one file. Fixes must preserve the device-group dispatch table rather than assuming one path is dead.

## Unresolved Cross-Chunk References

- `lpfc_sli4_init_rpi_hdrs()` is cut off at line 8854. The post/create/error handling for RPI header memory, plus `lpfc_sli4_remove_rpi_hdrs()` and related RPI management, continue after this chunk.
- Probe/remove, interrupt request/free, CPU hotplug implementation, queue processing, PCI error handlers, module init/exit, and miscdevice registration are later in `lpfc_init.c` and are not covered here.
- Several forward declarations at the top are implemented after this chunk, including CPU hotplug helpers, interrupt enable/disable, queue verification, bootstrap mailbox management, CQ event pool helpers, and SLI-4 device reset prep.
- Most called helpers are implemented in other LPFC files such as mailbox, SLI, SCSI, NVME/NVMET, discovery, ELS, VPORT, and logging modules; their internal contracts are only inferable from call sites in this chunk.
- The exact device probe path that chooses SLI-3 versus SLI-4 resource setup, binds PCI IDs, and invokes phase2 worker startup is outside the requested range.


### chunk_a06106bc4cb8_0002 lines 8855-15820

# Chunk Research: chunk_a06106bc4cb8_0002

Source: `sources/linux/drivers/scsi/lpfc/lpfc_init.c`
Line range: 8855-15820

## Scope

This chunk covers a large middle-to-tail section of `lpfc_init.c`. It begins in the error tail of a preceding SLI4 RPI post helper, then defines SLI4 RPI header allocation/removal, generic HBA and physical-port host allocation helpers, SLI3 and SLI4 PCI BAR/register mapping, SLI4 POST and configuration mailbox readers, queue allocation/setup/teardown, CQ event pooling, PCI function reset, interrupt setup for SLI3 and SLI4, CPU affinity and CPU hotplug support, SLI3 and SLI4 probe/remove/suspend/resume/error-recovery paths, firmware update helpers, SLI4 capability checks, module registration, debug-log dumping, and module exit.

## APIs and Symbols

- RPI/header management: `lpfc_sli4_create_rpi_hdr()` allocates a 4 KiB coherent DMA header page and records it on `phba->sli4_hba.lpfc_rpi_hdr_list`; `lpfc_sli4_remove_rpi_hdrs()` walks that list, frees DMA backing buffers, and resets `next_rpi`.
- HBA/host lifecycle: `lpfc_hba_alloc()`, `lpfc_hba_free()`, `lpfc_create_shost()`, `lpfc_destroy_shost()`, `lpfc_setup_fdmi_mask()`, `lpfc_setup_bg()`, and `lpfc_post_init_setup()` connect PCI device state, `lpfc_hba`, `lpfc_vport`, `Scsi_Host`, FDMI masks, block-guard settings, timers, host attributes, and FC vendor events.
- PCI memory/register mapping: SLI3 uses `lpfc_sli_pci_mem_setup()` / `lpfc_sli_pci_mem_unset()` for BAR0 SLIM, BAR2 control registers, SLI2 SLIM DMA, and HBQ DMA. SLI4 uses `lpfc_sli4_pci_mem_setup()` / `lpfc_sli4_pci_mem_unset()` plus BAR helpers for interface types 0, 2, and 6.
- SLI4 mailbox/configuration helpers: `lpfc_sli4_post_status_check()`, `lpfc_create_bootstrap_mbox()`, `lpfc_destroy_bootstrap_mbox()`, `lpfc_map_topology()`, `lpfc_sli4_read_config()`, `lpfc_setup_endian_order()`, `lpfc_pci_function_reset()`, and `lpfc_get_sli4_parameters()` use polled or waited mailbox commands and direct register reads to learn or change adapter state.
- Queue lifecycle: `lpfc_sli4_queue_verify()`, `lpfc_sli4_queue_create()`, `lpfc_alloc_io_wq_cq()`, `lpfc_sli4_queue_setup()`, `lpfc_sli4_queue_unset()`, `lpfc_sli4_queue_destroy()`, `lpfc_create_wq_cq()`, `lpfc_setup_cq_lookup()`, and `lpfc_free_rq_buffer()` allocate software queue descriptors, create firmware EQ/CQ/WQ/MQ/RQ objects, populate lookup tables, and unwind resources.
- CQ event pool: `lpfc_sli4_cq_event_pool_create()`, `lpfc_sli4_cq_event_pool_destroy()`, `__lpfc_sli4_cq_event_alloc()`, `lpfc_sli4_cq_event_alloc()`, `__lpfc_sli4_cq_event_release()`, `lpfc_sli4_cq_event_release()`, and `lpfc_sli4_cq_event_release_all()` manage slow-path CQE event objects.
- Interrupt and CPU mapping: SLI3 uses `lpfc_sli_enable_msix()`, `lpfc_sli_enable_msi()`, `lpfc_sli_enable_intr()`, and `lpfc_sli_disable_intr()`. SLI4 uses `lpfc_sli4_enable_msix()`, `lpfc_sli4_enable_msi()`, `lpfc_sli4_enable_intr()`, and `lpfc_sli4_disable_intr()`, with `lpfc_cpu_map_array_init()`, `lpfc_hba_eq_hdl_array_init()`, `lpfc_cpu_affinity_check()`, `lpfc_cpuhp_get_eq()`, `lpfc_cpu_offline()`, `lpfc_cpu_online()`, and IRQ affinity helpers.
- Congestion and capability helpers: `lpfc_cgn_calc_crc32()`, `lpfc_init_congestion_buf()`, `lpfc_init_congestion_stat()`, `lpfc_reg_congestion_buf()`, `lpfc_unreg_congestion_buf()`, `lpfc_sli4_oas_verify()`, and `lpfc_sli4_ras_init()` initialize host DMA telemetry state and adapter feature flags.
- Probe/remove/power/error paths: `lpfc_pci_probe_one_s3()`, `lpfc_pci_probe_one_s4()`, their remove/suspend/resume/error handlers, and dispatchers `lpfc_pci_probe_one()`, `lpfc_pci_remove_one()`, `lpfc_pci_suspend_one()`, `lpfc_pci_resume_one()`, `lpfc_io_error_detected()`, `lpfc_io_slot_reset()`, and `lpfc_io_resume()` bridge PCI core callbacks to SLI generation-specific flows.
- Firmware and module entry points: `lpfc_write_firmware()`, `lpfc_sli4_request_firmware_update()`, `lpfc_log_write_firmware_error()`, `lpfc_init()`, `lpfc_exit()`, `lpfc_dmp_dbg()`, and `lpfc_dbg_print()` cover firmware object writes, Linux firmware loading, PCI driver registration, CPU hotplug state registration, debug ring output, and module metadata.

## Control Flow

- SLI4 RPI header creation exits early when RPI headers are not required, extents are in use, or the RPI range is exhausted. Otherwise it allocates `lpfc_dmabuf`, coherent DMA memory, then `lpfc_rpi_hdr`; failures unwind in reverse allocation order.
- Generic probe setup starts with `lpfc_hba_alloc()`, PCI enabling, API-table selection, memory mapping, resource setup, host creation, sysfs attribute allocation, interrupt selection, HBA setup, post-init SCSI/FC notifications, and static vport creation.
- SLI3 probe (`lpfc_pci_probe_one_s3()`) configures SLI3 memory and IOCB lists, then loops over interrupt modes. It retries lower interrupt modes when MSI/MSI-X setup appears successful but the active interrupt test fails.
- SLI4 probe (`lpfc_pci_probe_one_s4()`) initializes poll lists, SLI4 resources, CPU maps, interrupt handlers, CPU affinity, physical `Scsi_Host`, SLI4 HBA setup, optional NVME localport registration, optional firmware update, static vports, and CPU hotplug registration.
- SLI4 queue creation is split into host memory allocation and firmware object setup. `lpfc_sli4_queue_create()` allocates descriptor objects and software arrays; `lpfc_sli4_queue_setup()` issues mailbox-backed queue create operations in dependency order: EQs, IO CQ/WQs, mailbox CQ/MQ, NVMET CQ/MRQ, ELS/NVME LS queues, unsolicited RQs, EQ delay setup, and CQ lookup.
- Queue teardown is also split: `lpfc_sli4_queue_unset()` destroys firmware queue objects; `lpfc_sli4_queue_destroy()` waits for queue users, cleans poll state, frees queue descriptors, NVMET arrays, and CQ lookup state.
- Interrupt enable paths attempt MSI-X first, then MSI, then INTx according to `cfg_use_msi`. SLI4 MSI-X may either request kernel-managed affinity or assign affinities from `irq_aff_mask` depending on `irq_chann_mode`; after allocation it lowers `cfg_irq_chann` if the platform returns fewer vectors.
- CPU offline handling migrates IRQ affinity where needed, finds EQs whose vector would otherwise disappear, and starts polling them. CPU online handling restores affinity and stops polling EQs whose mapped hardware queue belongs to the online CPU.
- Remove and suspend paths stop I/O, vports, timers, worker threads, interrupts, queues, sysfs/debugfs, NVME/NVMET bindings, congestion-buffer registration, and PCI resources in generation-specific order.
- PCI error recovery dispatches by `phba->pci_dev_grp`: normal errors abort outstanding FCP rings, frozen channels prepare for reset, slot reset reenables PCI and interrupts, and resume brings the device online or restarts it after SLI4 reset staging.
- Module init registers the misc management device, attaches FC transports, initializes command templates and CPU hotplug state, then registers the PCI driver. Module exit deregisters those global resources in reverse broad order.

## State and Side Effects

- Mutates many `struct lpfc_hba` fields: PCI BAR physical/virtual mappings, SLI interface register addresses, model strings, queue depth, interrupt type/mode, SLI flags, queue descriptor pointers, CQ lookup table, CPU maps, EQ handler array, congestion telemetry fields, RPI/XRI/VPI/VFI/FCFI resource limits, NVME/NVMET capability flags, topology, link speed, and RAS/OAS support flags.
- Allocates coherent DMA memory for SLI2 SLIM, HBQs, bootstrap mailbox, RPI headers, congestion buffers elsewhere consumed here, firmware write pages, and SLI4 queue pages.
- Registers kernel-visible objects and callbacks: `Scsi_Host`, FC transport attributes, sysfs/debugfs resources, IRQ handlers, PCI driver callbacks, misc device `/dev/lpfcmgmt`, CPU hotplug multi-state instances, firmware loader callbacks, and optional NVME/NVMET transport bindings.
- Uses locks around shared state: `hbalock` for RPI header list updates, queue-free flags, mailbox state, and CQ event pool operations; per-list locks for aborted ELS XRI and async CQ event queues; `port_list_lock` for vport list removal.
- Uses timers and worker threads: poll timers, HBA timers, CPU hotplug polling timer, CMF timers, and `lpfc_do_work` worker threads are started, stopped, canceled, or synchronized at different lifecycle stages.
- Updates hardware and firmware state through BAR reads/writes, PCI config access, function reset, INIT_PORT control writes, MSI mailbox commands, SLI_CONFIG mailbox commands, queue create/destroy mailboxes, EQ delay modification, and firmware object writes.

## Dependencies

- Linux PCI, DMA, interrupt, CPU hotplug, firmware, miscdevice, SCSI host, FC transport, NVME-FC, timer, kthread, cpumask, per-CPU, RCU, and list APIs.
- LPFC mailbox and SLI helpers defined outside this chunk, including `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, `lpfc_sli4_config()`, `lpfc_read_config()`, queue create/destroy helpers, `lpfc_sli_hba_setup()`, `lpfc_sli4_hba_setup()`, and offline/online helpers.
- Register and bitfield macros for SLI interface families, BAR offsets, queue sizes, mailbox opcodes, topology modes, congestion settings, interrupt modes, PCI device groups, and firmware image metadata.
- Probe and remove ordering depends on earlier setup functions outside the chunk: parameter parsing, `lpfc_id_table`, memory-pool setup internals, API table contents, SLI ring definitions, HBQ definitions, and transport templates.
- SLI4 CPU mapping depends on `lpfc_present_cpu`, `lpfc_next_present_cpu()`, `lpfc_next_online_cpu()`, `lpfc_get_eq_hdl()`, `lpfc_get_aff_mask()`, and optional x86 topology APIs.

## Risks and Edge Cases

- The range begins inside a prior function's failure path, so the immediate caller and successful RPI post path are outside this chunk. The visible tail removes posted RPIs and returns `-ENODEV` on post failure.
- SLI4 RPI header creation reads `next_rpi` under lock but updates `rpi_hdr->next_rpi` without visibly advancing `phba->sli4_hba.next_rpi` in this chunk; correctness depends on adjacent RPI posting/allocation code outside the chunk.
- Several teardown functions assume non-NULL resources after prior successful setup. For example, bootstrap mailbox destroy and some queue/RQ cleanup paths rely on setup ordering or caller guards, rather than local NULL checks on every nested pointer.
- Queue destruction waits while `LPFC_QUEUE_FREE_WAIT` remains set. If another path fails to clear that flag, unload/reset can stall indefinitely.
- `lpfc_sli4_xri_exchange_busy_wait()` intentionally waits forever after logging every long interval until ELS, IO, and NVMET XRI busy lists drain. This protects device reset sequencing but can hang unload if completions never arrive.
- SLI4 `lpfc_sli4_read_config()` subtracts four reserved queues from `qmin`; if firmware reports very small queue counts, unsigned underflow risk is mitigated only by expected firmware resource minima and later comparisons.
- Interrupt setup has several partially initialized states. Failure labels free already requested IRQs and vectors, but CPU map entries and EQ handler metadata may remain populated until later init/reset paths reinitialize them.
- CPU affinity logic must handle sparse CPU IDs, offline CPUs, all-vectors-affinitized platforms, and NUMA/NHT modes. Incorrect mapping can reduce queue utilization or leave EQs polling after hotplug transitions.
- SLI4 PCI error handling uses `HBA_PCI_ERR` to avoid duplicate reset preparation, but the default case calls `lpfc_sli4_prep_dev_for_reset()` after a conditional call, so repeated preparation is possible for unknown states.
- Probe/remove flows are high blast-radius: sysfs, SCSI host references, PCI resources, interrupts, worker threads, queues, and DMA pools must be unwound in strict order. Early-return paths in resume failures may leave a restarted worker thread or partially enabled interrupt state for upper recovery code to handle.
- Firmware update compares image revision to decoded current firmware revision and writes chunks through DMA buffers. It relies on firmware image structure validity from `request_firmware()` and on `lpfc_wr_object()` updating `offset` sanely.
- Module init cleanup order should be watched: after `fc_attach_transport()` for the vport template fails, the code releases the main transport before jumping to `unregister`; after CPU hotplug setup failure, both transport templates are released.

## Unresolved Cross-Chunk References

- The function preceding line 8855, including the successful SLI4 RPI post path and how `lpfc_sli4_create_rpi_hdr()` is consumed, is outside this chunk.
- Definitions for most hardware-facing helpers are outside this chunk: mailbox construction, queue create/destroy, EQ/CQ doorbell writers, HBA setup, HBA down/offline/online, IOCB allocation, SGL and command-response buffer cleanup, RAS DMA allocation, CMF handling, and NVME/NVMET transport registration.
- Structure definitions for `struct lpfc_hba`, `struct lpfc_sli4_hdw_queue`, `struct lpfc_queue`, `struct lpfc_rpi_hdr`, `struct lpfc_cgn_info`, mailbox payloads, and bitfield accessors are outside this chunk and determine field layout, locking expectations, and DMA sizes.
- The code references global objects outside the range: `lpfc_id_table`, transport function tables, `lpfc_hba_index`, `lpfc_cpuhp_state`, `lpfc_present_cpu`, `lpfc_pldv_detect`, module parameters, HBQ definitions, and command templates.
- The probe dispatcher depends on PCI IDs and SLI interface register semantics outside this chunk to choose SLI3 versus SLI4. Later runtime paths that call these helpers after probe, such as online/offline and board-mode sysfs operations, are not fully visible here.
- The final module metadata and init/exit hooks are visible, but adjacent declarations before this range define the driver IDs, transport templates, module parameters, and helper prototypes needed to understand all registration side effects.

