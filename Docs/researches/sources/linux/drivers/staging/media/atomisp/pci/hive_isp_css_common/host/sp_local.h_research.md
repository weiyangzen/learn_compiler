# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS ISP core block.

## Important APIs/data structures
macros/register constants `__SP_LOCAL_H_INCLUDED__`, `sp_address_of`, `store_sp_int`, `store_sp_ptr`, `load_sp_uint`, `load_sp_array_uint8`, `load_sp_array_uint16`, `load_sp_array_uint`, `store_sp_var`, `store_sp_array_uint8`, and 5 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"sp_global.h"`; SP control/DMEM definitions.

## Integration points
Called through the `sp_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
