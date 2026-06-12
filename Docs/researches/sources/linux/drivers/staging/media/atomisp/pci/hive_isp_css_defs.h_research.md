# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_defs.h

## Purpose
This register-definition header captures hardware constants for the AtomISP CSS ISP core block so higher-level host and firmware code can address registers and pack fields consistently.

## Important APIs/data structures
macros/register constants `_hive_isp_css_defs_h__`, `HIVE_ISP_CTRL_DATA_WIDTH`, `HIVE_ISP_CTRL_ADDRESS_WIDTH`, `HIVE_ISP_CTRL_MAX_BURST_SIZE`, `HIVE_ISP_DDR_ADDRESS_WIDTH`, `HIVE_ISP_HOST_MAX_BURST_SIZE`, `HIVE_ISP_NUM_GPIO_PINS`, `HIVE_ISP_DDR_DMA_SPECS`, `HIVE_ISP_DDR_WORD_BITS`, `HIVE_ISP_DDR_WORD_BYTES`, and 332 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
