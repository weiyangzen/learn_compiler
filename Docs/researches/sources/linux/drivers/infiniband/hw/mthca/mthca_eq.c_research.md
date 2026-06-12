# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_eq.c

## Purpose
This file implements mthca event queues, interrupt handlers, EQ context creation/destruction, event dispatch to CQ/QP/SRQ/command handlers, interrupt register mapping, MSI-X/shared IRQ setup, and memfree EQ ICM mapping.

## Important APIs/Data Structures
- `struct mthca_eq_context` is the firmware EQ context image.
- `struct mthca_eqe` describes completion, command, QP, SRQ, CQ error, and port-change events.
- `mthca_eq_int()` consumes software-owned EQEs and dispatches each event type.
- Hardware-specific helpers update EQ consumer indexes and request notifications for Tavor or Arbel.
- `mthca_init_eq_table()` / `mthca_cleanup_eq_table()` allocate EQs, request IRQs, map event masks, arm EQs, and release resources.
- `mthca_map_eq_icm()` / `mthca_unmap_eq_icm()` handle memfree EQ context page mapping.

## Control Flow
Initialization allocates the EQ number allocator, maps interrupt/EQ registers, creates completion/async/command EQs, requests either three MSI-X vectors or one shared IRQ, maps async and command event masks, then arms each EQ. Interrupt handlers clear interrupts, scan the appropriate EQs, call `mthca_eq_int()`, update consumer indexes, and rearm notifications. Each EQE is returned to hardware after its event-specific handler runs.

## Dependencies
- Uses Linux interrupt, PCI, DMA, slab, MMIO, and memory barrier APIs.
- Depends on command wrappers for `SW2HW_EQ`, `HW2SW_EQ`, `MAP_EQ`, and ICM mapping.
- Calls CQ, QP, SRQ, and command event handlers declared through `mthca_dev.h`.
- Uses register offsets from `mthca_config_reg.h`.

## Integration Points
- `mthca_main.c` initializes EQs before switching commands to event-driven mode.
- `mthca_cmd_event()` receives command completions from command EQEs.
- CQ completion events call into `mthca_cq_completion()`, and async events propagate as RDMA core events.

## Risks
- Consumer-index updates require barriers before giving EQEs back to hardware.
- MSI-X and shared IRQ paths differ by device mode and must be paired with correct free/synchronize behavior in users.
- The source snapshot shows duplicated text around one function signature and a brace in the EQ creation path; a normal kernel build would catch any actual syntax issue.
- EQ overflow warnings indicate that consumer indexes were not advanced quickly enough.

## Test/Build Signals
- Build signal is successful compilation with interrupt handlers and EQ context setup.
- Runtime signals include passing the command `NOP` interrupt test, receiving completion callbacks, port-change events, command completions, and clean IRQ release during teardown.
