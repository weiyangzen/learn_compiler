# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS DMA engine block.

## Important APIs/data structures
macros/register constants `__DMA_LOCAL_H_INCLUDED__`, `_DMA_FSM_GROUP_CMD_IDX`, `_DMA_FSM_GROUP_ADDR_A_IDX`, `_DMA_FSM_GROUP_ADDR_B_IDX`, `_DMA_FSM_GROUP_CMD_CTRL_IDX`, `_DMA_FSM_GROUP_FSM_CTRL_IDX`, `_DMA_FSM_GROUP_FSM_CTRL_STATE_IDX`, `_DMA_FSM_GROUP_FSM_CTRL_REQ_DEV_IDX`, `_DMA_FSM_GROUP_FSM_CTRL_REQ_ADDR_IDX`, `_DMA_FSM_GROUP_FSM_CTRL_REQ_STRIDE_IDX`, and 42 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"dma_global.h"`, `<bits.h>`, `<hive_isp_css_defs.h>`, `<dma_v2_defs.h>`; SP control/DMEM definitions.

## Integration points
Called through the `dma_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
