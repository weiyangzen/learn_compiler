# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr_transport.c

## Purpose

This file implements the MPI3MR driver's SAS transport integration. It turns firmware-discovered SAS topology into Linux SAS transport objects (`sas_phy`, `sas_port`, `sas_rphy`), keeps that topology synchronized across device events and controller resets, and exposes SAS management operations such as SMP passthrough, phy reset, link error retrieval, phy enable/disable, and link speed changes.

It is the bridge between MPI3 configuration/admin commands and the SCSI/SAS transport layer. The file owns HBA phy creation, direct and expander-attached port creation, expander node lifetime, target-device reporting/removal into SAS transport, and the `sas_function_template` callbacks registered by the driver.

## Important APIs and Data Structures

- `mpi3mr_post_transport_req()` serializes transport admin commands through `mrioc->transport_cmds`, posts with `mpi3mr_admin_request_post()`, waits for completion, extracts masked IOC status, copies valid replies, and faults/checks the controller on timeout.
- `rep_manu_request` / `rep_manu_reply`, `phy_error_log_request` / `phy_error_log_reply`, and `phy_control_request` / `phy_control_reply` model SMP frames carried through MPI3 SMP passthrough.
- `struct host_port` is a temporary reset-refresh table containing attached SAS address, phy mask, handle, IO-unit port id, match state, and lowest phy.
- Internal topology objects are from `mpi3mr.h`: `mpi3mr_ioc`, `mpi3mr_sas_node`, `mpi3mr_sas_phy`, `mpi3mr_sas_port`, `mpi3mr_hba_port`, and `mpi3mr_tgt_dev`.
- Public/non-static integration functions include `mpi3mr_get_hba_port_by_id()`, `mpi3mr_update_links()`, `mpi3mr_sas_host_refresh()`, `mpi3mr_sas_host_add()`, `mpi3mr_refresh_sas_ports()`, `mpi3mr_refresh_expanders()`, `mpi3mr_expander_add()`, `mpi3mr_expander_node_remove()`, `mpi3mr_expander_remove()`, `mpi3mr_report_tgtdev_to_sas_transport()`, and `mpi3mr_remove_tgtdev_from_sas_transport()`.
- `mpi3mr_transport_functions` binds Linux SAS transport callbacks: `get_linkerrors`, `get_enclosure_identifier`, `get_bay_identifier`, `phy_reset`, `phy_enable`, `set_phy_speed`, and `smp_handler`.

## Control Flow

Transport commands start in `mpi3mr_post_transport_req()`: the function takes the transport command mutex, rejects concurrent use, marks the command pending, posts an admin request, blocks on completion, converts timeout into controller fault handling, then resets command state before releasing the mutex.

Initial HBA exposure flows through `mpi3mr_sas_host_add()`. It reads SAS IO Unit page 0 to learn the number of phys, allocates the HBA `mpi3mr_sas_phy` array, reads per-phy page 0, creates missing `mpi3mr_hba_port` objects, allocates/adds Linux `sas_phy` objects with `mpi3mr_add_host_phy()`, then reads device/enclosure pages to populate HBA SAS address and enclosure data. Later refreshes use `mpi3mr_sas_host_refresh()` to reread IO Unit page 0, ensure HBA ports exist, update attached handles, and call `mpi3mr_update_links()`.

Device exposure flows through `mpi3mr_report_tgtdev_to_sas_transport()`. It confirms the target is SAS/SATA and transport is enabled, ensures the SAS host exists/refreshed, resolves the parent SAS address and HBA port, determines the negotiated logical link rate, updates the parent phy link state, marks the target host-exposed, and calls `mpi3mr_sas_port_add()`. If the SCSI target does not appear outside driver-load time, it removes the SAS port again.

`mpi3mr_sas_port_add()` locates the parent SAS node, populates remote identify data from device page 0, sanity-removes any phys already bound to the same remote address, gathers matching phys, allocates a Linux `sas_port`, adds phys, allocates either an end-device rphy or expander rphy, calls `sas_rphy_add()`, links the new port into the parent node list, and for expanders sends SMP report-manufacture to fill expander metadata.

Expander addition starts in `mpi3mr_expander_add()`. It reads expander page 0, resolves the parent handle/address and HBA port, recursively creates missing parent expanders, updates parent link state when needed, avoids duplicates, allocates a `mpi3mr_sas_node`, creates the expander's parent-facing SAS port, allocates all expander phys from expander page 1, and finally links the node into `mrioc->sas_expander_list`.

Removal is recursive. `mpi3mr_expander_node_remove()` first removes child end devices or child expanders, removes the expander's SAS port, unlinks the expander node, and frees its phy array. `mpi3mr_sas_port_remove()` unlinks a port from a parent node, clears matching remote identify records, deletes SAS transport phys and the SAS port unless driver processing is stopped, updates current-event pending flags, and frees the internal port.

Reset recovery uses `mpi3mr_refresh_sas_ports()` and `mpi3mr_refresh_expanders()`. Host-port refresh builds a current firmware view from SAS IO Unit page 0 and device page 0, marks existing host ports dirty, matches current ports to old ports by SAS address plus lowest phy, overlapping phy mask, or SAS address alone, then updates IO-unit port ids and adds/removes phys. Expander refresh marks all expanders nonresponding, walks firmware expanders by GET_NEXT_HANDLE, adds missing ones, updates changed handles, and removes nodes still marked nonresponding.

SAS transport callbacks branch on whether a phy belongs to the HBA or an expander. HBA operations use MPI3 config pages or IO Unit Control commands. Expander operations use SMP passthrough frames. SMP passthrough from BSG maps request/reply scatterlists, copies multi-segment buffers through coherent memory when needed, submits an MPI3 SMP passthrough request, copies the MPI reply into `job->reply`, transfers reply payload back, and completes the BSG job.

## Dependencies

- Linux kernel SAS/SCSI transport APIs: `sas_phy_alloc()`, `sas_phy_add()`, `sas_port_alloc_num()`, `sas_port_add()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_port_delete()`, `sas_end_device_alloc()`, `sas_expander_alloc()`, `sas_rphy_add()`, `rphy_to_expander_device()`, `bsg_job_done()`, and `struct sas_function_template`.
- MPI3MR internal firmware/config helpers: `mpi3mr_admin_request_post()`, `mpi3mr_cfg_get_dev_pg0()`, `mpi3mr_cfg_get_sas_io_unit_pg0()`, `mpi3mr_cfg_get_sas_io_unit_pg1()`, `mpi3mr_cfg_set_sas_io_unit_pg1()`, `mpi3mr_cfg_get_sas_phy_pg0()`, `mpi3mr_cfg_get_sas_phy_pg1()`, `mpi3mr_cfg_get_sas_exp_pg0()`, `mpi3mr_cfg_get_sas_exp_pg1()`, `mpi3mr_cfg_get_enclosure_pg0()`, `mpi3mr_add_sg_single()`, and reset/fault helpers.
- Kernel synchronization and lifetime rules: mutexes for single transport commands, spinlocks around target and SAS-node lists, reference helpers `mpi3mr_tgtdev_get()` / `mpi3mr_tgtdev_put()`, Linux list APIs, DMA mapping/coherent allocation, and endian conversion helpers.
- Firmware-defined MPI3 constants and page structures from the MPI3MR headers, plus SAS transport enum values such as `SAS_END_DEVICE`, `SAS_EDGE_EXPANDER_DEVICE`, and `SAS_LINK_RATE_*`.

## Integration Points

- Called from MPI3MR discovery/event paths when SAS/SATA target devices are added or removed.
- Called during controller reset recovery to refresh HBA ports and expanders against the firmware's post-reset topology.
- Supplies `mpi3mr_transport_functions` to the SCSI/SAS transport registration path through the global `mpi3mr_transport_template`.
- Coordinates with target-device host exposure through `mpi3mr_remove_tgtdev_from_host()`, `host_exposed`, `sas_transport_attached`, and `pend_sas_rphy_add` fields.
- Uses `mrioc->current_event` to mark events pending at the SCSI midlayer while rphys/ports are being added or removed.
- Shares HBA-port identity through `phy->hostdata`, target `sas_sata_inf.hba_port`, and expander node `hba_port`.

## Risks

- Topology lifetime is lock-sensitive. Several helpers require `sas_node_lock` or `tgtdev_lock`, and missed locking or stale pointers could corrupt lists or race with reset/removal.
- Error paths around `mpi3mr_sas_port_add()` and `mpi3mr_expander_add()` mix Linux SAS object allocation, target references, and internal list state; partial failures risk leaks or inconsistent `phy_belongs_to_port`/`pend_sas_rphy_add` state.
- `mpi3mr_post_transport_req()` supports only one outstanding transport command; callers that ignore `-1` during concurrent SAS management operations may surface transient management failures.
- Reset and PCI error recovery checks prevent many operations, but topology refresh/removal can still observe changing firmware state and must tolerate missing handles or pages.
- Phy masks are stored in fixed-width fields. The file warns/skips when host phy count can exceed the mask capacity, so high-phy-count hardware is a boundary risk.
- SMP passthrough subtracts four bytes from BSG DMA lengths for request/response SGE sizes; malformed or too-small payloads would be a sensitive validation area.
- Endian handling differs by source: MPI pages are little-endian while SMP payload counters use big-endian fields.

## Test and Build Signals

- Build coverage requires `CONFIG_SCSI_MPI3MR` and SAS transport support in the kernel tree containing `mpi3mr.h` and MPI3 headers.
- Useful compile signals include no missing prototypes for the exported `mpi3mr_*` transport functions, no struct layout mismatches with MPI3 page definitions, and no warnings around pointer arithmetic on coherent DMA buffers.
- Runtime validation should cover direct-attached SAS/SATA devices, expander-attached devices, multi-phy wide ports, expander add/remove, target hotplug, controller reset recovery, and PCI error recovery paths.
- SAS sysfs/transport checks should confirm phys, ports, rphys, enclosure identifiers, bay identifiers, negotiated/min/max link rates, and link error counters are populated as expected.
- Management-path validation should exercise `smp_utils`/BSG SMP passthrough, phy link reset, hard reset, enable/disable, and speed changes on both HBA and expander phys.
