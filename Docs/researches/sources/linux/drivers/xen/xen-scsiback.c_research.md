# Research: sources/linux/drivers/xen/xen-scsiback.c

## Purpose
`xen-scsiback.c` is a Xen PV SCSI backend and Linux target-core fabric module. It exposes target-core LUNs to a Xen frontend over a vscsi shared ring, translates guest virtual SCSI IDs to target portal group LUNs, maps frontend grant pages into scatterlists, submits SCSI commands or task-management requests to target-core, and reports completions back to the guest.

## Important APIs and Data Structures
- `struct vscsibk_info` is per-Xenbus backend instance state: Xenbus device, frontend domid, event IRQ, back ring, v2p translation list, request counter, waitqueue, and grant page cache.
- `struct vscsibk_pend` is per-request state stored in target session command maps: request ID, CDB, direction, grants/pages, scatterlist, sense buffer, `se_cmd`, and TMR completion.
- `struct v2p_entry` maps guest channel/target/lun to a `scsiback_tpg` and target LUN with kref lifetime.
- `struct scsiback_tport`, `scsiback_tpg`, and `scsiback_nexus` implement target-core fabric objects, portal groups, nexus/session state, aliases, and frontend reference counts.
- `scsiback_ops` is the `target_core_fabric_ops` table.
- `scsiback_driver` is the Xenbus backend driver for `vscsi`.

## Control Flow
Module init requires a Xen domain, registers the Xenbus backend, then registers the target-core fabric template. Xenbus probe allocates `vscsibk_info`, advertises `feature-sg-grant`, initializes locks/lists/page cache, and moves to `InitWait`. When the frontend reaches `Initialised`, `scsiback_map()` reads `ring-ref` and `event-channel`, maps the shared ring, binds a threaded late-EOI IRQ, hotplugs configured LUN mappings from Xenstore, and switches to `Connected`.

The IRQ thread repeatedly calls `scsiback_do_cmd_fn()`, validates ring producer indexes, copies requests, translates virtual IDs, allocates pending request slots from the target session tag pool, and dispatches by action. CDB requests map grant references into pages/scatterlists and call `target_submit_prep()`/`target_submit()`. Abort and reset requests call `target_submit_tmr()` and wait for `queue_tm_rsp()`. Target-core completion callbacks set result status, unmap grants, send a ring response with optional sense data, drop v2p references, and release target command references.

Configfs target flow creates target ports from `naa.`, `fc.`, or `iqn.` names, creates `tpgt_N` groups, creates/drops nexus sessions through the `nexus` attribute, tracks linked LUN count, and stores optional aliases used by Xenstore physical device strings.

## Dependencies
The backend depends on Xenbus, Xen grant-table page cache, Xen event channels, `xen/interface/io/vscsiif.h`, Linux SCSI constants, scatterlists, configfs, and target-core fabric APIs. It also depends on ring macros for `vscsiif_back_ring` and target-core session/tag lifetime semantics.

## Integration Points
Xenstore supplies frontend ring/event configuration and per-LUN mappings under `vscsi-devs/<entry>/{state,p-dev,v-dev}`. Target-core configfs supplies available target ports, portal groups, nexus, LUN links, and aliases. Frontend drivers consume ring responses and `feature-sg-grant`. Xenbus state transitions control connection, hotplug, reconfiguration, and shutdown.

## Risks
Grant mapping is complex: indirect SG grant lists, bounds checks, page cache usage, and cleanup must stay synchronized or pages/handles leak. Ring overflow handling deliberately keeps the event channel masked on error. `scsiback_disconnect()` waits for unreplied requests, so hung target commands can delay teardown. Target nexus removal is blocked by active LUN links or frontend references. The code uses fixed `VSCSI_NAMELEN` limits for aliases and names and mutates the `phy` string while parsing. Hotplug failures write per-device Xenbus state `Closed`, which frontend tools must handle.

## Test and Build Signals
Build requires Xen, Xenbus backend support, grant-table APIs, and target-core fabric support. Runtime signals include successful registration of `xen-backend:vscsi` and fabric `xen-pvscsi`, configfs creation of WWNs/TPGs/nexus, Xenstore `feature-sg-grant`, ring mapping and threaded IRQ binding, correct LUN hotplug state changes, CDB completion responses with sense/residual fields, grant unmap cleanup, and clean module exit unregistering both target and Xenbus drivers.
