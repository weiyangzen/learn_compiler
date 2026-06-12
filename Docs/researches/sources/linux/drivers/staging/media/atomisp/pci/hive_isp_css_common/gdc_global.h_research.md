# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/gdc_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS GDC block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `gdc_channel_ID_t`, `gdc_bits_per_pixel_t`, `N_GDC_PARAM`, `origin_x`, `gdc_scale_param_mem_s`, `gdc_warp_param_mem_s`; macros/register constants `__GDC_GLOBAL_H_INCLUDED__`, `IS_GDC_VERSION_2`, `GDC_PARAM_ICX_LEFT_ROUNDED_IDX`, `GDC_PARAM_OXDIM_FLOORED_IDX`, `GDC_PARAM_OXDIM_LAST_IDX`, `GDC_PARAM_WOIX_LAST_IDX`, `GDC_PARAM_IY_TOPLEFT_IDX`, `GDC_PARAM_CHUNK_CNT_IDX`, `GDC_PARAM_BPP_IDX`, `GDC_PARAM_BLOCK_HEIGHT_IDX`, and 12 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"gdc_v2_defs.h"`.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
