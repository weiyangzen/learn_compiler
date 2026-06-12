# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/hmem_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS histogram memory block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
types `hmem_data_t`; macros/register constants `__HMEM_GLOBAL_H_INCLUDED__`, `IS_HMEM_VERSION_1`, `ISP_HIST_ADDRESS_BITS`, `ISP_HIST_ALIGNMENT`, `ISP_HIST_COMP_IN_PREC`, `ISP_HIST_DEPTH`, `ISP_HIST_WIDTH`, `ISP_HIST_COMPONENTS`, `ISP_HIST_ALIGNMENT_LOG2`, `HMEM_SIZE_LOG2`, and 5 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"isp.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
