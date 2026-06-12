# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_private.h

## Purpose
This private inline header provides low-level event FIFO register or memory accessors used when the block is compiled inline or by its host implementation.

## Important APIs/data structures
functions `event_wait_for`, `cnd_event_wait_for`, `event_receive_token`, `event_send_token`, `is_event_pending`, `can_event_send_token`; macros/register constants `__EVENT_FIFO_PRIVATE_H`

## Control flow
The inline helpers validate IDs and base-address availability with `assert()`, compute an address from the block base plus a register or memory offset, and call `ia_css_device_load_uint32()`/`ia_css_device_store_uint32()` or related accessors.

## Dependencies
includes `"event_fifo_public.h"`, `"device_access.h"`, `"assert_support.h"`, `<bits.h>`; CSS device MMIO access helpers; `assert_support.h` validation.

## Integration points
Called through the `event_fifo_private` public interface included by higher-level AtomISP CSS code.

## Risks
The helpers are thin MMIO wrappers. They rely on valid IDs, initialized base-address tables, and correct register units; assertion coverage may disappear or change depending on build configuration.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
