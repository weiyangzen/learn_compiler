# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/dma_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS DMA engine block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `dma_channel`, `dma_connection`, `dma_extension`, `dma_transfer_type_t`, `dma_config_type_t`, `dma_port_config`, `dma_channel_config`; macros/register constants `__DMA_GLOBAL_H_INCLUDED__`, `IS_DMA_VERSION_2`, `HIVE_ISP_NUM_DMA_CONNS`, `HIVE_ISP_NUM_DMA_CHANNELS`, `N_DMA_CHANNEL_ID`, `_DMA_PACKING_SETUP_PARAM`, `_DMA_HEIGHT_PARAM`, `_DMA_STRIDE_A_PARAM`, `_DMA_ELEM_CROPPING_A_PARAM`, `_DMA_WIDTH_A_PARAM`, and 53 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"dma_v2_defs.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
