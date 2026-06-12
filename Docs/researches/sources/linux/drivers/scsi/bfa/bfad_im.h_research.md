# Research: sources/linux/drivers/scsi/bfa/bfad_im.h

## Purpose
`bfad_im.h` declares the BFAD initiator-mode interface shared across the driver. It defines SCSI/FC limits, command-private state, IM port and itnim structures, binding structures, AEN helpers, host lifecycle prototypes, queue-depth helpers, transport/template externs, and BSG entry point declarations.

## Important APIs/Data Structures
- Constants include `FCPI_NAME`, `MAX_FCP_TARGET`, `MAX_FCP_LUN`, reset timeouts, and queue-full ramp-up timing.
- `struct bfad_cmd_priv` is per-SCSI-command private storage, with packed task status in `status` and a wait queue pointer used by task management.
- `struct bfad_im_port_s` ties a BFAD port to its SCSI host, IDR ID, binding list, mapped itnim list, and optional FC vport.
- `struct bfad_itnim_s` represents an initiator-target nexus and holds FCS/BFA itnim pointers, Linux `fc_rport`, SCSI target ID/channel, work item, state, and queue-depth timing.
- `enum bfad_itnim_state` models itnim lifecycle states from none to online/offline/free.
- `struct bfad_fcp_binding` records target binding by PWWN, NWWN, or FCID.
- `struct bfad_im_s` owns the adapter IM workqueue and AEN notification work.
- Inline helpers `bfad_priv()`, `bfad_get_im_port()`, `bfad_get_aen_entry()`, and `bfad_im_post_vendor_event()` centralize command private lookup, host-private lookup, and AEN queueing.

## Control Flow
- SCSI command paths allocate `struct bfad_cmd_priv` through host-template `.cmd_size`; callbacks use `bfad_priv()` to coordinate task-management waits.
- Host-private storage contains `struct bfad_im_port_pointer`, allowing SCSI/FC callbacks to recover `struct bfad_im_port_s` through `bfad_get_im_port()`.
- FCS itnim callbacks update `bfad_itnim_s` state and queue `itnim_work`; `bfad_im.c` work handlers use the state enum to create/delete Linux FC rports.
- AEN producers call `bfad_get_aen_entry()` to move entries from the free queue to active queue, then `bfad_im_post_vendor_event()` fills metadata and queues notification work once FC4 probe is complete.

## Dependencies
- Includes `bfa_fcs.h` for FCS object types and BFA AEN definitions.
- Relies on `struct bfad_s` and `struct bfad_port_s` from `bfad_drv.h`; this header is normally included after or alongside `bfad_drv.h`.
- Uses Linux SCSI, FC transport, workqueue, waitqueue, IDR/list, and time APIs through included driver headers.

## Integration Points
- `bfad_im.c` implements most prototypes and consumes all core IM structs.
- `bfad_attr.c` uses IM declarations for transport callbacks, speed support, vport host groups, and BSG hooks.
- `bfad_bsg.c` uses `bfad_get_im_port()` for BSG job routing and touches IM port/itnim state for LUN mask and FC pass-through operations.
- Core BFAD driver code uses IM probe, port creation/deletion, SCSI host allocation, and interrupt prototype declarations.

## Risks
- The command-private `status` bit layout stores completion and task status in one unsigned long; future status expansion must preserve `IO_DONE_BIT` and the shift contract.
- `bfad_im_post_vendor_event()` documents Y2106/2038 concerns because it stores seconds in fields consumed by user space.
- Inline AEN queue movement assumes the free and active queues are initialized and protected only by `bfad_aen_spinlock`.
- `bfad_get_im_port()` assumes the SCSI host private area contains a valid pointer wrapper; misuse before host initialization or after teardown would be unsafe.
- IM structs expose mutable fields broadly, so lifecycle invariants depend on disciplined locking in implementation files.

## Test/Build Signals
- Build coverage should verify all externs match definitions in `bfad_im.c`, `bfad_attr.c`, and `bfad_bsg.c`.
- Runtime signals include valid SCSI host private lookup, correct rport `dd_data` sizing from FC templates, AEN vendor events reaching FC transport, and command-private wait logic working for task management.
- Static checks should focus on lifetime of `bfad_im_port_s`, `bfad_itnim_s`, `fc_rport->dd_data`, and AEN queue entries.
