# Research: sources/linux/drivers/staging/media/atomisp/pci/css_trace.h

## Purpose
This header defines the CSS trace-buffer ABI shared by SP, ISP, and host tools: trace item/header layouts, buffer partitioning, major/minor encodings, command signatures, and field pack/unpack macros.

## Important APIs/data structures
types `DBG_commands`, `trace_item_t`, `trace_header_t`, `TRACE_CORE_ID`, `TRACE_DUMP_FORMAT`; macros/register constants `__CSS_TRACE_H_`, `MAX_SCRATCH_DATA`, `MAX_CMD_DATA`, `HDR_HDR_OFFSET`, `HDR_COMMAND_OFFSET`, `HDR_DATA_OFFSET`, `HDR_DEBUG_SIGNATURE_OFFSET`, `HDR_DEBUG_POINTER_OFFSET`, `HDR_STATUS_OFFSET`, `HDR_STATUS_OFFSET_BYTE`, and 95 more

## Control flow
There is no runtime control flow. Compile-time `TRACE_ENABLE_*` switches determine per-core buffer sizes and addresses, then macros derive header/data offsets and encode trace words for producers and dump tools.

## Dependencies
includes `<type_support.h>`, `"sh_css_internal.h"`; SP control/DMEM definitions.

## Integration points
Part of the AtomISP staging driver CSS hardware-abstraction layer for the ISP core block.

## Risks
The header is an ABI contract. Structure layout, offsets, or trace-buffer partition changes must remain synchronized with firmware and any host decoder; disabled trace sizes can underflow derived data-size expressions if used carelessly.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
