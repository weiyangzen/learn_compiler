# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/irq_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS IRQ controller block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `irq_sw_channel_id_t`; macros/register constants `__IRQ_GLOBAL_H_INCLUDED__`, `IS_IRQ_VERSION_2`, `IS_IRQ_MAP_VERSION_2`, `IRQ_SW_CHANNEL_OFFSET`

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<system_local.h>`, `"irq_types_hrt.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
