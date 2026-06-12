# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_guc_regs.h

## Purpose
This header centralizes GuC and HuC-facing MMIO register definitions, bit fields, interrupt vector bits, doorbell registers, DMA boot/load registers, scratch registers, and VF-accessible GuC host interrupt registers for the Xe driver.

## Important APIs/Data Structures
The file exports register macros such as `GUC_STATUS`, `GUC_WOPCM_SIZE`, `DMA_CTRL`, `GUC_SEND_INTERRUPT`, `GUC_TLB_INV_CR`, `GUC_HOST_INTERRUPT`, `VF_SW_FLAG(n)`, and interrupt bits like `GUC_INTR_GUC2HOST`. It also defines `struct guc_doorbell_info`, a packed 64-byte hardware-monitored doorbell cacheline with `db_status`, `cookie`, and reserved padding.

## Control Flow
There are no functions. Runtime code selects these constants when programming GuC boot, WOPCM, DMA copy, interrupt, TLB invalidation, doorbell, and VF communication paths.

## Dependencies
It includes Linux compiler/types headers and `regs/xe_reg_defs.h` for `XE_REG`, `REG_BIT`, `REG_GENMASK`, and field preparation helpers.

## Integration Points
GuC firmware loading, HuC loading, CT communication, VF interrupt delivery, doorbell setup, and GuC interrupt handling consume these macros. `struct guc_doorbell_info` must match the hardware cacheline contract used by doorbell allocation code.

## Risks
Several definitions are hardware contract values; wrong offsets or masks can break firmware boot, interrupts, DMA transfers, or VF behavior. The duplicate `GUC_TLB_INV_CR` block is easy to edit inconsistently if one copy changes and the other does not.

## Test/Build Signals
Build coverage comes from any Xe code including this header. Runtime signals are GuC/HuC boot success, GuC interrupt delivery, doorbell operation, and tests that exercise GuC buffer, relay, G2G, and ID/doorbell managers.
