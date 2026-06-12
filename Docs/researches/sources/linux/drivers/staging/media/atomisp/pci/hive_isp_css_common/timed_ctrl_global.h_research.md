# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/timed_ctrl_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS timed controller block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
macros/register constants `__TIMED_CTRL_GLOBAL_H_INCLUDED__`, `IS_TIMED_CTRL_VERSION_1`, `HIVE_TIMED_CTRL_GPIO_PIN_0_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_1_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_2_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_3_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_4_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_5_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_6_BIT_ID`, `HIVE_TIMED_CTRL_GPIO_PIN_7_BIT_ID`, and 16 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"timed_controller_defs.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
