# Research: sources/linux/drivers/infiniband/hw/efa/efa_admin_defs.h

## Purpose
`efa_admin_defs.h` defines common EFA admin queue, completion queue, asynchronous event queue, and event queue entry formats. It provides the shared descriptors and phase/command-id masks used by admin command submission and interrupt processing.

## Important APIs/Data Structures
- `enum efa_admin_aq_completion_status` maps device completion status to semantic outcomes.
- `struct efa_admin_aq_common_desc` carries command ID, opcode, and phase/control-data flags.
- `struct efa_admin_ctrl_buff_info` describes direct or indirect control buffers.
- `struct efa_admin_aq_entry` and `struct efa_admin_acq_entry` are fixed-size admin submission and completion entries.
- `struct efa_admin_aenq_entry` describes asynchronous events with group, syndrome, phase, timestamp, and inline data.
- `struct efa_admin_eqe` and `struct efa_admin_comp_event` define completion event queue entries.
- Bit masks such as `EFA_ADMIN_AQ_COMMON_DESC_PHASE_MASK`, `EFA_ADMIN_ACQ_COMMON_DESC_COMMAND_ID_MASK`, and `EFA_ADMIN_EQE_EVENT_TYPE_MASK` support descriptor parsing.

## Control Flow
The header itself is declarative. In `efa_com.c`, admin submission sets command ID and phase in `aq_common_desc`, the device writes `acq_common_desc` with matching command ID/status/phase, and completion handlers validate phase bits before reading the rest of each DMA entry. AENQ and EQ interrupt handlers similarly use phase bits to determine which entries are owned by the device.

## Dependencies
It depends on `efa_common_mem_addr` via control buffer descriptors and Linux bit macros through including contexts. It is included by `efa_com.h`, which exposes the admin queue structures, and by admin command headers that embed these descriptors.

## Integration Points
`efa_com_cmd_exec()` uses AQ/ACQ entries for all synchronous admin commands. `efa_com_aenq_intr_handler()` uses AENQ entries and group fields to dispatch async events. `efa_com_eq_comp_intr_handler()` uses EQEs to notify CQ completion handlers.

## Risks
Phase-bit handling is a ring ownership protocol; reading entries before validating phase can race DMA writes. Command IDs are only 12 bits and are composed with context IDs in `efa_com.c`, so depth and mask assumptions must match. Incorrect status interpretation can map firmware errors to misleading Linux errno values.

## Test/Build Signals
Build validates struct layout users. Runtime signals include admin command completion matching, MSI-X and polling completion modes, AENQ event dispatch, EQ completion dispatch, ring wrap with phase toggling, and timeout behavior when no valid phase appears.
