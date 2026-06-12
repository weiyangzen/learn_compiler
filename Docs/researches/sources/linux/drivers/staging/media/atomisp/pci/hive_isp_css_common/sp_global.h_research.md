# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/sp_global.h

## Purpose
This global header defines the shared hardware contract for the AtomISP CSS ISP core block: version markers, sizes, register constants, and public data shapes consumed by host and firmware-side code.

## Important APIs/data structures
macros/register constants `__SP_GLOBAL_H_INCLUDED__`, `SP_PMEM_WIDTH_LOG2`, `SP_PMEM_SIZE`, `SP_DMEM_SIZE`, `SP_PC_REG`, `SP_SC_REG`, `SP_START_ADDR_REG`, `SP_ICACHE_ADDR_REG`, `SP_IRQ_READY_REG`, `SP_IRQ_CLEAR_REG`, and 43 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<system_local.h>`, `<scalar_processor_2400_params.h>`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
