# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/debug_private.h

## Purpose
This private inline header provides low-level debug buffer register or memory accessors used when the block is compiled inline or by its host implementation.

## Important APIs/data structures
functions `is_debug_buffer_empty`, `debug_dequeue`, `debug_synch_queue`, `debug_synch_queue_isp`, `debug_synch_queue_ddr`; macros/register constants `__DEBUG_PRIVATE_H_INCLUDED__`, `__INLINE_ISP__`

## Control flow
The inline helpers validate IDs and base-address availability with `assert()`, compute an address from the block base plus a register or memory offset, and call `ia_css_device_load_uint32()`/`ia_css_device_store_uint32()` or related accessors.

## Dependencies
includes `"debug_public.h"`, `"sp.h"`, `"isp.h"`, `"assert_support.h"`; `assert_support.h` validation; SP control/DMEM definitions.

## Integration points
Called through the `debug_private` public interface included by higher-level AtomISP CSS code.

## Risks
The helpers are thin MMIO wrappers. They rely on valid IDs, initialized base-address tables, and correct register units; assertion coverage may disappear or change depending on build configuration.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
