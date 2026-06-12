# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_sync_mngr_glbl_regs.h

## Purpose
Defines the global register map for the DCORE1 synchronization manager. The large bank includes interrupt or mask state, privilege and ASID policy, completion-queue provisioning for 64 queues, low-bandwidth address or data injection registers, and per-CQ increment-mode control.

## Important APIs/Data Structures
The API is the `mmDCORE1_SYNC_MNGR_GLBL_*` namespace. The major data structures are 64-entry completion-queue tables (`CQ_BASE_ADDR_L/H_*`, `CQ_SIZE_LOG2_*`, `CQ_PI_*`, `CQ_SEC_*`, `CQ_INC_MODE_*`) plus the global policy registers that govern interrupts, ASID behavior, and LBW accesses. The header exports 590 address macros over the range `0x431E000`-`0x431E94C`; representative entries are `mmDCORE1_SYNC_MNGR_GLBL_SM_SEI_MASK`, `mmDCORE1_SYNC_MNGR_GLBL_SM_SEI_CAUSE`, `mmDCORE1_SYNC_MNGR_GLBL_L2H_CPMR_L`, `mmDCORE1_SYNC_MNGR_GLBL_L2H_CPMR_H`, `mmDCORE1_SYNC_MNGR_GLBL_L2H_MASK_L`, `mmDCORE1_SYNC_MNGR_GLBL_L2H_MASK_H`.

## Control Flow
The inferred flow is to set global policy first, provision completion-queue entries in loops across queue IDs, use the LBW address or data registers for synchronized writes or notifications, and then monitor interrupt or cause state as work completes.

## Dependencies
Depends on synchronization-manager software and any higher-level scheduler that allocates CQ IDs. It also depends on external semantics for the packed queue and policy fields.

## Integration Points
Integrates with system-wide synchronization and completion tracking for DCORE1 workloads. This bank likely acts as a rendezvous point between compute engines and host or firmware completion logic.

## Risks
The repeated 64-entry tables make off-by-one queue indexing the dominant risk. Security and ASID policy registers also mean mistakes can become cross-context isolation bugs rather than simple functional failures.

## Test/Build Signals
Build signal is successful inclusion. Runtime signals are correct CQ behavior, sensible interrupt state, and healthy synchronized-write semantics after representative queue entries are programmed.
