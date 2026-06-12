# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/debug.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS debug buffer block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `debug_buffer_init`, `debug_buffer_ddr_init`, `debug_buffer_setmode`; macros/register constants `__INLINE_SP__`; file-scope data `debug_data`, `debug_data_ptr`

## Control flow
`debug_buffer_init()` and `debug_buffer_ddr_init()` set host globals and mirror buffer addresses into SP DMEM via `sp_dmem_store_uint32()`. `debug_buffer_setmode()` updates the static `debug_data` mode field after checking the mode enum.

## Dependencies
includes `"debug.h"`, `"hmm.h"`, `"debug_private.h"`, `"sp.h"`, `"assert_support.h"`; `assert_support.h` validation; SP control/DMEM definitions.

## Integration points
Called through the `debug` public interface included by higher-level AtomISP CSS code.

## Risks
The globals default to all-ones sentinel addresses. Callers that publish debug state before initialization can point firmware at invalid DMEM/DDR addresses.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
