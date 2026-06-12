# Research: sources/linux/drivers/vhost/scsi.c

## Purpose
`scsi.c` implements the vhost SCSI target fabric driver. It exposes a `/dev/vhost-scsi` misc device for virtio-scsi guests and registers a target-core/configfs fabric named `vhost` so userspace can create target ports, TPGs, LUN links, and initiator nexus state. The file translates virtio-scsi control/event/I/O virtqueue requests into Linux target-core `se_cmd` operations and completes responses back to guest vrings.

## Important APIs/Data Structures
- `struct vhost_scsi` owns `struct vhost_dev`, an array of `struct vhost_scsi_virtqueue`, endpoint target mapping (`vs_tpg`), event work/list state, inflight flush bookkeeping, and negotiated WWPN.
- `struct vhost_scsi_virtqueue` wraps `struct vhost_virtqueue` and adds command pools, tag bitmap, pinned page scratch space, completion work, and two inflight counters for flush handoff.
- `struct vhost_scsi_cmd` tracks one virtio-scsi command: descriptor head, SGL/protection SGL tables, response iovs, target-core `se_cmd`, sense data, dirty-log entries, completion list node, and inflight reference.
- `struct vhost_scsi_tport`, `struct vhost_scsi_tpg`, and `struct vhost_scsi_nexus` model target-core fabric/configfs state.
- `vhost_scsi_ioctl()` handles endpoint, ABI, event-missed, feature, worker, and generic vhost ioctls.
- `vhost_scsi_set_endpoint()` and `vhost_scsi_clear_endpoint()` connect/disconnect a vhost instance to configfs-created target portal groups.
- `vhost_scsi_handle_vq()`, `vhost_scsi_ctl_handle_vq()`, and `vhost_scsi_evt_work()` process IO, control, and event queues.
- `target_core_fabric_ops vhost_scsi_ops` integrates command callbacks and configfs fabric construction/destruction.

## Control Flow
Open allocates the vhost SCSI object, clamps `max_io_vqs`, allocates control, event, and IO vqs, initializes event/completion work, initializes shared vhost state with `vhost_dev_init()`, and primes inflight tracking.

Endpoint setup validates all vrings, allocates a target-index array, walks the global `vhost_scsi_list` for TPGs with an active nexus and matching WWPN, takes target-core configfs dependencies, allocates per-IO-vq command pools for already configured queues, installs the target array as each vq backend, initializes vring access, flushes to publish the new endpoint, and stores `vs->vs_tpg`.

IO queue processing disables notifications, repeatedly obtains descriptor chains with logging support, copies/parses virtio-scsi request headers, validates LUN and target mapping, obtains a command tag, maps guest data/protection iovs into scatterlists or copies misaligned data into allocated pages, initializes/submits a target-core command, and requeues when queue weight is exceeded. Target-core completion callbacks queue commands onto the vhost completion work, which writes `virtio_scsi_cmd_resp`, logs dirty writes, adds used descriptors, and signals the guest.

Control queue handling covers task-management functions and async notification control paths, returning typed virtio-scsi responses. Event queue handling sends hotplug/hotunplug or missed-event notifications via `vs_event_work` after target-core LUN link/unlink hooks call `vhost_scsi_hotplug()` or `vhost_scsi_hotunplug()`.

Clear endpoint removes all vq backends, flushes old inflight work, destroys command pools/log storage, releases configfs dependencies and TPG references, flushes again so old `vs_tpg` readers are gone, frees the target array, and clears the WWPN.

## Dependencies
- Shared vhost core: vring setup, descriptor translation, dirty logging, worker assignment, eventfd notification, and owner/memory ioctls.
- Linux target-core fabric APIs: `target_register_template`, `target_setup_session`, `target_submit_prep`, `target_submit`, `target_remove_session`, `core_tpg_register`, and `core_tpg_deregister`.
- SCSI/virtio-scsi protocol definitions for CDBs, LUN encoding, TMF/control/event response structures, task attributes, and T10 PI.
- Kernel memory/pinning/scatterlist helpers, `sbitmap` tags, linked-list completions, configfs attributes, and module parameters.

## Integration Points
- Exposes misc device `vhost-scsi`; userspace configures it through vhost ioctls and vhost-scsi endpoint/event ioctls.
- Registers target-core fabric `vhost` with configfs callbacks for WWNs, TPGs, TPG attributes, nexus creation, and LUN link/unlink notification.
- Supports `VHOST_NEW_WORKER`, `VHOST_FREE_WORKER`, `VHOST_ATTACH_VRING_WORKER`, and `VHOST_GET_VRING_WORKER` by delegating to `vhost_worker_ioctl()`.
- Feature surface includes common vhost features plus `VIRTIO_SCSI_F_HOTPLUG` and `VIRTIO_SCSI_F_T10_PI`.
- Dirty logging integrates through per-command `vhost_log` arrays and `vhost_scsi_log_write()`.

## Risks
- Endpoint lifetime crosses device mutex, global fabric mutex, TPG mutex, vq mutex, target-core configfs dependencies, and inflight refs; ordering bugs can cause deadlocks or use-after-free.
- Command SGL mapping pins or allocates memory and must unwind precisely on partial failures, misalignment fallback, target submission failure, abort, and release.
- Inflight flush correctness is essential before clearing endpoints or freeing command pools because completions can arrive from target-core after virtqueue work has been drained.
- Legacy descriptor layouts and response iov splitting increase copy fault surface.
- T10 PI support changes protection SGL allocation/mapping and depends on both negotiated feature state and fabric protection attributes.
- Event accounting (`vs_events_nr`, `vs_events_missed`) can drop notifications if queue state, feature state, or backend clearing is mishandled.

## Test/Build Signals
- Build coverage requires vhost, virtio-scsi, target-core, configfs, and SCSI target support.
- Runtime setup should create a vhost target port/TPG/nexus through configfs, link a LUN, open `/dev/vhost-scsi`, configure owner/memory/vrings, set endpoint, and issue guest SCSI read/write/inquiry commands.
- Negative tests should cover missing nexus, duplicate endpoint, endpoint clear with outstanding I/O, invalid target/LUN, command pool exhaustion, and malformed descriptor layouts.
- Feature tests should cover hotplug events, T10 PI negotiation, dirty logging, multiple IO vqs, and worker attach/free ioctls.
