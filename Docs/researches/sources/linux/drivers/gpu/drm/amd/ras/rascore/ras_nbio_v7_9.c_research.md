# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.c

## Purpose
`ras_nbio_v7_9.c` implements NBIO 7.9 RAS register handling. It clears RAS controller and ATHUB error-event doorbell interrupt statuses when BIF ring handling is disabled, and reads memory partition/NPS mode from NBIO partition status.

## Important APIs/Data Structures
The exported ops table is `ras_nbio_v7_9`. Internal register definitions cover `BIF_BX0_BIF_DOORBELL_INT_CNTL`, `BIF_BX0_BIF_INTR_CNTL`, and `BIF_BX_PF0_PARTITION_MEM_STATUS` fields. Version callbacks implement controller IRQ handling, ATHUB IRQ handling, and memory partition mode read.

## Control Flow
Controller IRQ handling reads the doorbell interrupt control register, checks `RAS_CNTLR_INTERRUPT_STATUS`, sets the clear bit, and writes the register back. ATHUB handling does the same for `RAS_ATHUB_ERR_EVENT_INTERRUPT_STATUS`, then calls `ras_core_handle_fatal_error()`. NPS mode reads partition memory status, extracts the mode bitfield, and returns `ffs(mem_mode)`.

## Dependencies
It depends on `ras.h`, `ras_nbio_v7_9.h`, SOC15 register read/write macros, `REG_GET_FIELD`, `REG_SET_FIELD`, and `ras_core_handle_fatal_error()`.

## Integration Points
Selected by `ras_nbio.c` for NBIO 7.9.x. `ras_core_get_curr_nps_mode()` uses its NPS callback, and fatal ATHUB interrupts flow to core fatal notification.

## Risks
The controller interrupt path has a TODO and only clears status. `ffs(mem_mode)` assumes exactly one valid mode bit or at least a meaningful first set bit. Register field names and masks must match hardware definitions.

## Test/Build Signals
Tests should mock register values for no interrupt, controller interrupt, ATHUB interrupt, and multi-bit NPS mode. Build should verify SOC15 macros and field definitions resolve.
