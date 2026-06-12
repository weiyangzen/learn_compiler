# Research: sources/linux/drivers/scsi/device_handler/scsi_dh_rdac.c

## Purpose
`scsi_dh_rdac.c` implements the LSI/Engenio/NetApp E-Series RDAC multipath device handler. It identifies array/LUN/controller ownership through vendor VPD pages, tracks controller objects shared by paths, blocks passive paths, and performs failover by batching MODE SELECT commands that transfer specified LUNs.

## Important APIs/Data Structures
- RDAC mode page structures (`rdac_pg_legacy`, `rdac_pg_expanded`, headers, and `rdac_mode_common`) describe MODE SELECT payloads for legacy 6-byte and expanded 10-byte commands.
- VPD structs (`c2_inquiry`, `c4_inquiry`, `c8_inquiry`, `c9_inquiry`) model RDAC vendor pages for feature, controller slot, LUN identity, array identity, mode, ownership, and path priority.
- `struct rdac_controller` is shared per array/controller/host and contains array ID/name, controller index, MODE SELECT payload storage, kref, work item, queued activations, and a list of associated handler data.
- `struct rdac_dh_data` is per SCSI device: controller pointer, LUN number, RDAC mode, active/passive state, ownership, preferred path flag, and cached VPD buffers.
- `rdac_dh` registers `prep_fn`, `check_sense`, `attach`, `detach`, and `activate`.

## Control Flow
Attach allocates `rdac_dh_data`, reads VPD page 0xC8 for LUN and array identity, initializes or reuses a shared controller from page 0xC4, reads page 0xC9 to determine ownership/mode/preferred state, reads page 0xC2 to choose MODE SELECT(6) or MODE SELECT(10), then stores handler data.

Activation refreshes ownership with `check_ownership()`. In classic RDAC mode, unowned LUNs require activation; in IOSHIP mode, activation is requested only for unowned preferred paths. Activation queues `rdac_queue_data` on the shared controller. `send_mode_select()` runs on the ordered workqueue, splices queued requests, builds a payload with `rdac_failover_get()`, sends MODE SELECT, updates path state on success, and invokes each callback.

Request preparation rejects I/O if `h->state` is passive. `rdac_check_sense()` maps selected NOT READY, ILLEGAL REQUEST, and UNIT ATTENTION codes into retry, path failure, or default handling. Detach flushes queued work if needed, removes the handler from the controller list, releases the controller kref, synchronizes RCU, and frees state.

## Dependencies
The handler depends on SCSI device-handler APIs, SCSI VPD helpers, `scsi_execute_cmd()`, sense handling, workqueues, RCU list traversal, krefs, spinlocks, and kernel module parameters. It relies on LSI RDAC vendor VPD page formats and MODE SELECT page 0x2c.

## Integration Points
- Registers under handler name `"rdac"`.
- Uses global controller tracking to coordinate multiple paths/LUNs on the same array/controller.
- Uses `kmpath_rdacd` ordered workqueue to serialize MODE SELECT failover work.
- Updates `sdev->access_state` for all paths under a controller based on ownership and preference.
- Exposes `rdac_logging` module parameter for failover and sense logging.

## Risks
- Controller sharing depends on array ID, controller index, and host matching; incorrect identification can merge or split failover state improperly.
- VPD parsers rely on fixed vendor page signatures and byte offsets.
- Workqueue batching and detach require careful synchronization; queued MODE SELECT work can race with path removal.
- MODE SELECT payload selection depends on page 0xC2 max LUN support; wrong `use_ms10` selection can send invalid command formats.
- Passive/active state is cached and can become stale after external controller ownership changes.

## Test/Build Signals
- Build requires `CONFIG_SCSI_DH_RDAC`.
- Module initialization should register the handler and create `kmpath_rdacd`.
- Runtime attach should log LUN number, RDAC/AVT/IOSHIP mode, and owned/unowned state.
- Tests should cover VPD page validation failures, shared controller reuse/release, MODE SELECT(6) and MODE SELECT(10), queued multi-LUN activation, sense-driven passive marking, and detach while work is queued.
