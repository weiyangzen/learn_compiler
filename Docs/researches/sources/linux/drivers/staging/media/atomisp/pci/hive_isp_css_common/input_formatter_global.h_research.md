# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/input_formatter_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS input formatter block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `input_formatter_cfg_t`, `input_formatter_cfg_s`; macros/register constants `__INPUT_FORMATTER_GLOBAL_H_INCLUDED__`, `IS_INPUT_FORMATTER_VERSION2`, `IS_INPUT_SWITCH_VERSION2`, `_HIVE_INPUT_SWITCH_GET_FSYNC_REG_LSB`, `HIVE_SWITCH_N_CHANNELS`, `HIVE_SWITCH_N_FORMATTYPES`, `HIVE_SWITCH_N_SWITCH_CODE`, `HIVE_SWITCH_M_CHANNELS`, `HIVE_SWITCH_M_FORMATTYPES`, `HIVE_SWITCH_M_SWITCH_CODE`, and 39 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `<system_local.h>`, `"if_defs.h"`, `"str2mem_defs.h"`, `"input_switch_2400_defs.h"`.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
