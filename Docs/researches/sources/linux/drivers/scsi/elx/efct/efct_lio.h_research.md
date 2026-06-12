# Research: sources/linux/drivers/scsi/elx/efct/efct_lio.h

## Purpose

`efct_lio.h` declares the EFCT target-core integration data model. It defines logging helpers, target device state, per-initiator node state, per-command LIO state bits, NPIV/physical nport and TPG configfs objects, NodeACL metadata, and target driver init/exit prototypes.

## Important APIs/Data Structures

- Logging/state macros: `efct_lio_io_printf()`, `efct_lio_tmfio_printf()`, and `efct_set_lio_io_state()`.
- `struct efct_lio_wq_data`: workqueue payload for session setup/removal.
- `struct efct_scsi_tgt`: per-device target state, including SGE/SGL limits, watermark counters, LIO nport/TPG pointers, vport list, spinlock, and WWNN.
- `struct efct_node`: per-initiator target node/session state with kref, EFC node pointer, LIO session pointer, active IO list, FC IDs, VPI/RPI, and abort count.
- `EFCT_LIO_STATE_*` bits: traceable state machine markers for command, data, response, TMF, abort, release, and completion phases.
- `struct efct_scsi_tgt_io`: embedded in `struct efct_io`; contains `se_cmd`, sense buffer, DMA direction, task attributes, LUN, state, TMF metadata, segment tracking, error state, aborting flag, response-sent flag, and transferred length.
- `struct efct_lio_nport`, `efct_lio_vport`, `efct_lio_tpg`, `efct_lio_tpg_attrib`, `efct_lio_nacl`, and `efct_lio_vport_list_t`: configfs and NPIV-facing objects.

## Control Flow

The structures declared here are populated by `efct_lio.c`. `struct efct_scsi_tgt` is initialized when a device is brought up. Configfs paths create `efct_lio_nport` or `efct_lio_vport`, then bind a `efct_lio_tpg` to target core. Initiator login creates an `efct_node`, and command receive embeds target-core state in `efct_io.tgt_io`. State bits are ORed into `tgt_io.state` as target-core callbacks and EFCT SCSI callbacks advance commands through receive, data movement, status, TMF, abort, release, and final completion.

## Dependencies

The header includes `efct_scsi.h` and `<target/target_core_base.h>`. It therefore depends on target-core types such as `struct se_cmd`, `struct se_session`, `struct se_portal_group`, `struct se_node_acl`, and `struct se_wwn`, as well as EFCT/EFC types, Linux lists, krefs, spinlocks, atomics, work structs, and FC host/vport types.

## Integration Points

- `efct_io.h` embeds `struct efct_scsi_tgt_io` in every software IO.
- `efct_lio.c` implements all target-core behavior using these structures.
- `efct_scsi.c` and `efct_unsol.c` access `efct_node` and `tgt_io` fields for active IO lists, tags, LUN, TMF, and abort state.
- `efct_xport.c` indirectly initializes `struct efct_scsi_tgt` through target device lifecycle calls.

## Risks

- State bits are cumulative rather than exclusive; consumers must treat them as trace flags, not a strict enum.
- `struct efct_node` active IO list locking must be respected by SCSI allocation/free and ABTS lookup.
- Per-device `vport_list` is protected by `efct_lio_lock`; configfs and session lookup paths must use it consistently.
- The header exposes target-core objects directly, so kernel target-core API changes affect this layer.

## Test/Build Signals

Build should verify compatibility with target-core headers and the circular EFCT includes. Runtime signals include meaningful LIO state traces, stable active IO list handling, correct session refs, NPIV vport list integrity, and successful target template registration.
