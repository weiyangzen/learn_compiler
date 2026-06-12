# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_timer_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS GP timer block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
macros/register constants `__GP_TIMER_GLOBAL_H_INCLUDED__`, `GP_TIMER_COUNT_TYPE_HIGH`, `GP_TIMER_COUNT_TYPE_LOW`, `GP_TIMER_COUNT_TYPE_POSEDGE`, `GP_TIMER_COUNT_TYPE_NEGEDGE`, `GP_TIMER_COUNT_TYPE_TYPES`, `GP_TIMER_SEL`, `GP_TIMER_SIGNAL_SELECT`

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"hive_isp_css_defs.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
