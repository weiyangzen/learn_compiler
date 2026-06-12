# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-csi2-regs.h

## Purpose
This header is the register map for the IPU7 input-system CSI-2 and related ISYS IO blocks. It centralizes base offsets, per-port address macros, IRQ-control register offsets, CSI adapter registers, PHY-facing CDPHY/DWC register offsets, GPREG controls, and CSI receiver status bit definitions used by the ISYS CSI-2 and interrupt paths.

## Important APIs/Data Structures
- `IS_MAIN_*`, `IS_IO_*`, and `CSI_REG_*` macros define MMIO base addresses and per-port address calculations.
- `IS_IO_CSI2_ERR_LEGACY_IRQ_CTL_BASE(i)`, `IS_IO_CSI2_SYNC_LEGACY_IRQ_CTL_BASE(i)`, and `IS_IO_CSI2_LEGACY_IRQ_CTRL_BASE` identify per-port and shared CSI-2 legacy IRQ controllers.
- `IRQ_CTL_*` and `IRQ1_CTL_*` define the common status, clear, mask, and enable offsets used by CSI-2 code.
- `IPU7_CSI_RX_ERROR_IRQ_MASK`, `IPU7_CSI_RX_SYNC_IRQ_MASK`, and IPU7P5 variants define the bits reported by CSI receivers.
- The small enums near the end describe CSI front-end and adapter input selection values used when programming CSI receive path mode.

## Control Flow
The header has no executable control flow. Runtime users build MMIO addresses by adding these offsets to `isys->pdata->base` or a CSI2 receiver base and then perform `readl()`/`writel()` operations in CSI setup, IRQ enable/disable, and ISR code.

## Dependencies
The file depends only on common kernel macro availability such as `BIT()` through its includers. Its definitions are consumed by `ipu7-isys-csi2.c`, `ipu7-isys.c`, and `ipu7-isys-queue.c` in this work item.

## Integration Points
CSI-2 stream setup uses GPREG and adapter offsets to select sensor input, clocking, aggregation, and IRQ behavior. ISYS ISR handling uses the legacy IRQ controller offsets and masks to dispatch per-port CSI2 status. Queue and firmware paths include the header for shared ISYS register and CSI constants that tie streaming responses back to hardware event sources.

## Risks
The risk is definition drift from hardware documentation: an incorrect offset or mask can silently program the wrong register. Variant-specific masks for IPU7 versus later hardware are especially sensitive because the same driver switches behavior based on `is_ipu7()`. Broad macro-only headers also provide little type checking, so wrong base selection may still compile.

## Test/Build Signals
Build coverage comes from compiling the IPU7 staging media driver and catching undefined or type-incompatible macro use. Runtime signals are successful CSI-2 link bring-up, working SOF/EOF/error IRQs, and no unexpected MMIO fault or persistent interrupt storm during stream on/off.
