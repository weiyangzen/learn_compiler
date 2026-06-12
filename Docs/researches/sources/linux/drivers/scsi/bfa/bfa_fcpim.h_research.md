# Research: sources/linux/drivers/scsi/bfa/bfa_fcpim.h

## Purpose
Declares the BFA FCP initiator mode resource model, state-machine events, inline helpers, and public APIs used by the low-level driver, FCS layer, and OS-facing initiator path. It is the contract for ITN nexus management, SCSI I/O objects, task management objects, LUN masking, I/O profiling, and firmware I/O tag dispatch.

## Important APIs/Data Structures
Key structures are `struct bfa_fcp_mod_s`, `struct bfa_fcpim_s`, `struct bfa_itnim_s`, `struct bfa_ioim_s`, `struct bfa_ioim_sp_s`, `struct bfa_tskim_s`, `struct bfa_itn_s`, and `struct bfa_iotag_s`. Important enums are `enum bfa_ioim_event`, `enum bfa_tskim_event`, and `enum bfa_itnim_event`. Public APIs cover module memory/attach helpers, ITN lifecycle, IOIM allocation/start/abort/cleanup, TSKIM allocation/start/free, statistics and profiling, LUN mask operations, and throttle configuration. Helper macros map tags to arrays, expose `BFA_FCPIM`, select request queues, and update retry bits in IO tags.

## Control Flow
This header models a layered flow: `bfa_fcp_mod_s` owns global IO tags, sense DMA buffers, the ITN ISR table, and the embedded `bfa_fcpim_s`; `bfa_fcpim_s` owns arrays and queues for ITNIM, IOIM, and TSKIM resources; `bfa_itnim_s` represents a target nexus and owns active, pending, cleanup, task, and delayed-completion IO queues; `bfa_ioim_s` carries one SCSI command through firmware request, completion, abort, or cleanup states; `bfa_tskim_s` carries one task management command and its affected IO wait counter. Event enums define the transitions consumed by the implementation state machines.

## Dependencies
Includes `bfa.h`, `bfa_svc.h`, `bfi_ms.h`, `bfa_defs_svc.h`, and `bfa_cs.h`. The declarations depend on Linux list heads, SCSI LUN and command concepts, BFI IO/TM status definitions, Fibre Channel task-management command values, BFA timer/wait/callback helpers, firmware resource constants, and bfad-private IO/TM handle types.

## Integration Points
`bfa_fcs_fcpim.c` uses the ITN API and BFA callbacks to bridge FCS PRLI/rport state to firmware ITN state. The SCSI initiator driver uses `bfa_ioim_alloc`, `bfa_ioim_start`, `bfa_ioim_abort`, `bfa_tskim_alloc`, and `bfa_tskim_start` to submit work and receives callbacks declared here. Firmware interrupt dispatch uses `bfa_itn_isr`, `bfa_ioim_isr`, `bfa_ioim_good_comp_isr`, and `bfa_tskim_isr`. Management paths use stats/profile, LUN mask, and throttle APIs.

## Risks
Tag mapping macros assume configured counts are powers or masks compatible with firmware tag layout, especially `BFA_IOIM_IOTAG_MASK` and the ITN array mask. The retry tag bits must not collide with the IO tag identity bits. Queue ownership is spread across structures and depends on state-machine correctness in the C file. Public callbacks are declared here but implemented by upper layers, so signature drift breaks driver integration. Resource count min/max constants must remain aligned with firmware capabilities and memory allocation rules.

## Test/Build Signals
Compilation validates the API surface across `bfa_fcpim.c`, FCS initiator code, and bfad initiator code. Targeted checks should compile with varied firmware configuration counts, verify tag-to-object mapping, cover all IOIM/TSKIM/ITN event names used by implementation code, and exercise consumers of the LUN mask and throttle prototypes.
