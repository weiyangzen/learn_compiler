# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore3_mme_ctrl_lo_regs.h

## Purpose
Defines the low control register bank for the DCORE3 MME block. The layout mixes architectural status and command state, sync-object programming, QM stall coordination, redundancy or protection settings, PCU rate-limit controls, debug words, and interrupt handling.

## Important APIs/Data Structures
The API is the `mmDCORE3_MME_CTRL_LO_*` namespace. Important structures include the `ARCH_SYNC_OBJ_*` tuple, `PCU_RL_*` throttle controls, the datatype-specific `PCU_DUMMY_*` or protection registers, and the `INTR_CAUSE` or `INTR_MASK` or `INTR_CLEAR` cluster. The header exports 70 address macros over the range `0x46CB000`-`0x46CB4EC`; representative entries are `mmDCORE3_MME_CTRL_LO_ARCH_STATUS`, `mmDCORE3_MME_CTRL_LO_CMD`, `mmDCORE3_MME_CTRL_LO_ARCH_SYNC_OBJ_DW0`, `mmDCORE3_MME_CTRL_LO_ARCH_SYNC_OBJ_ADDR0`, `mmDCORE3_MME_CTRL_LO_ARCH_SYNC_OBJ_VAL0`, `mmDCORE3_MME_CTRL_LO_ARCH_SYNC_OBJ_ADDR1`.

## Control Flow
The map suggests a flow of issuing a command, programming sync-object destinations and thresholds, tuning PCU or throttling behavior, and then monitoring architectural status and interrupts.

## Dependencies
Depends on MME-control software and on external knowledge of how the PCU, EU, AGU, and QM subcomponents interpret these registers.

## Integration Points
Integrates with DCORE3 matrix-math engine bring-up, synchronization, throttling, and debug. The near-identical DCORE1 and DCORE3 layouts indicate the same programming model is replicated per dcore.

## Risks
Because the bank crosses multiple concerns, ordering mistakes are likely: for example, issuing commands before sync-object or throttle state is stable. The duplicated per-dcore headers also invite accidental use of the wrong base block.

## Test/Build Signals
Build signal is basic inclusion. Runtime evidence would be expected status changes, useful interrupt behavior, and successful compute sequencing after representative control state is programmed.
