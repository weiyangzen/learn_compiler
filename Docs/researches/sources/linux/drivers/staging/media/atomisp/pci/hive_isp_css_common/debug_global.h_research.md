# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/debug_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS debug buffer block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `debug_buf_mode_t`, `debug_data_s`, `debug_data_ddr_s`; macros/register constants `__DEBUG_GLOBAL_H_INCLUDED__`, `DEBUG_BUF_SIZE`, `DEBUG_BUF_MASK`, `DEBUG_DATA_ENABLE_ADDR`, `DEBUG_DATA_BUF_MODE_ADDR`, `DEBUG_DATA_HEAD_ADDR`, `DEBUG_DATA_TAIL_ADDR`, `DEBUG_DATA_BUF_ADDR`, `DEBUG_DATA_ENABLE_DDR_ADDR`, `DEBUG_DATA_BUF_MODE_DDR_ADDR`, and 4 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
