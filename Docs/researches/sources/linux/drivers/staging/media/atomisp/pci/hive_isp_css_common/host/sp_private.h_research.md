# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_private.h

## Purpose
This private inline header provides low-level ISP core register or memory accessors used when the block is compiled inline or by its host implementation.

## Important APIs/data structures
functions `sp_ctrl_store`, `sp_ctrl_load`, `sp_ctrl_getbit`, `sp_ctrl_setbit`, `sp_ctrl_clearbit`, `sp_dmem_store`, `sp_dmem_load`, `sp_dmem_store_uint8`, and 5 more; macros/register constants `__SP_PRIVATE_H_INCLUDED__`

## Control flow
The inline helpers validate IDs and base-address availability with `assert()`, compute an address from the block base plus a register or memory offset, and call `ia_css_device_load_uint32()`/`ia_css_device_store_uint32()` or related accessors.

## Dependencies
includes `"sp_public.h"`, `"device_access.h"`, `"assert_support.h"`; CSS device MMIO access helpers; `assert_support.h` validation; SP control/DMEM definitions.

## Integration points
Called through the `sp_private` public interface included by higher-level AtomISP CSS code.

## Risks
The helpers are thin MMIO wrappers. They rely on valid IDs, initialized base-address tables, and correct register units; assertion coverage may disappear or change depending on build configuration.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
