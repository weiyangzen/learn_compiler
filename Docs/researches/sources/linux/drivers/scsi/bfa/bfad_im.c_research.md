# Research: sources/linux/drivers/scsi/bfa/bfad_im.c

## Purpose
`bfad_im.c` implements the SCSI initiator-mode integration for BFAD. It registers SCSI host templates, attaches FC transport templates, allocates SCSI hosts for physical and virtual ports, maps FCS initiator-target nexuses to Linux FC remote ports, queues SCSI I/O into the BFA HAL, handles completions and SCSI error recovery, and posts vendor AENs.

## Important APIs/Data Structures
- Global transport state: `bfad_im_port_index`, `bfad_im_scsi_transport_template`, and `bfad_im_scsi_vport_transport_template`.
- BFA completion callbacks: `bfa_cb_ioim_done()`, `bfa_cb_ioim_good_comp()`, `bfa_cb_ioim_abort()`, and `bfa_cb_tskim_done()`.
- SCSI host callbacks: queuecommand, abort, LUN reset, target reset, `sdev_init`, `sdev_configure`, and `sdev_destroy`.
- FCS itnim callbacks: `bfa_fcb_itnim_alloc()`, `bfa_fcb_itnim_free()`, `bfa_fcb_itnim_online()`, and `bfa_fcb_itnim_offline()`.
- Host/port lifecycle APIs: `bfad_im_probe()`, `bfad_im_probe_undo()`, `bfad_im_port_new()`, `bfad_im_port_delete()`, `bfad_scsi_host_alloc()`, `bfad_scsi_host_free()`, and `bfad_im_scsi_host_alloc/free()`.
- Queue depth helpers `bfad_ramp_up_qdepth()` and `bfad_handle_qfull()` respond to good completions and queue-full signals.

## Control Flow
- Module initialization attaches the physical and vport FC transport templates; module exit releases them and destroys the IM port IDR.
- Per-adapter IM probe allocates `struct bfad_im_s`, creates an ordered workqueue, and initializes AEN notification work.
- New FCS ports get `struct bfad_im_port_s`; SCSI host allocation assigns an IDR ID, allocates a host using the physical or vport template, fills host limits, sets the FC transport template, and registers it through `scsi_add_host_with_dma()`.
- When FCS reports an itnim online/offline/free event, callbacks update `struct bfad_itnim_s` state and queue ordered work. The work handler adds or deletes Linux `fc_rport` objects, maintains `itnim_mapped_list`, and frees itnim memory on final state.
- `bfad_im_queuecommand_lck()` checks FC rport readiness and EEH state, maps SCSI DMA, validates HAL state and itnim presence, allocates a BFA IO object, stores it in `cmnd->host_scribble`, and starts the BFA IO.
- IO completion callbacks translate firmware IO statuses and SCSI status/residue/sense into `cmnd->result`, unmap DMA, clear `host_scribble`, adjust queue depth when needed, and call `scsi_done()`.
- SCSI error handlers issue BFA abort or task-management commands and wait for host-scribble or private-command completion state to indicate completion.

## Dependencies
- Includes `bfad_drv.h`, `bfad_im.h`, and `bfa_fcs.h`.
- Depends on Linux SCSI mid-layer, FC transport, workqueues, completions, wait queues, IDR, and DMA mapping.
- Calls BFA/FCS APIs for IO allocation/start/abort, task management, itnim/rport/lport state, LUN masking, boot WWNs, supported speed, and FC port attributes.
- Uses templates and sysfs groups declared in `bfad_attr.c` through `bfad_im.h`.

## Integration Points
- Core PCI/probe code calls IM probe and port/host setup through prototypes in `bfad_drv.h`.
- `bfad_attr.c` supplies FC function templates and host attribute groups consumed by this file.
- `bfad_bsg.c` uses `bfad_get_im_port()` and IM port state to locate the BFAD adapter for BSG requests.
- BFA/FCS layers call the `bfa_cb_*` and `bfa_fcb_*` functions when IOs and nexuses complete or change state.
- Linux SCSI and FC transport layers invoke the host templates and rport callbacks registered here.

## Risks
- `cmnd->host_scribble` is used as the in-flight BFA IO pointer; abort and completion races must clear/check it precisely.
- Error recovery waits can block indefinitely if task-management callbacks are lost.
- Itnim state transitions are split between interrupt-context callbacks and ordered workqueue processing; stale `fc_rport->dd_data` or list state would affect target lookup and sysfs callbacks.
- Queue-depth ramp-up/down applies to all LUNs for a target ID, so queue-full behavior on one LUN can reduce sibling devices.
- LUN masking assumes `rport->dd_data`, `itnim`, and `bfa_itnim` are valid during `sdev_init()`.
- `bfad_im_info()` uses a static buffer, so concurrent callers can race on the returned string.

## Test/Build Signals
- Build coverage should validate SCSI host template fields against the kernel version, especially `DEF_SCSI_QCMD`, `.sdev_configure`, `.cmd_size`, and FC transport interactions.
- Runtime tests need SCSI scan, target online/offline, queuecommand I/O, normal completion, underrun/sense handling, queue-full handling, abort, LUN reset, target reset, and vport host setup.
- Fault injection should cover HAL stopped, EEH busy/permanent failure, DMA-map failure, IO allocation failure, missing itnim, and lost/offline rport cases.
