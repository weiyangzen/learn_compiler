# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_metadata.h

## Purpose
This public header defines CSS metadata buffer configuration, layout information, and allocation/free APIs for CSI-2 embedded sensor metadata.

## Important APIs/Data Structures
`struct ia_css_metadata_config` specifies embedded data type and resolution. `struct ia_css_metadata_info` records resolved resolution, stride, and byte size. `struct ia_css_metadata` stores layout, CSS virtual address, and exposure ID. The APIs are `ia_css_metadata_allocate()` and `ia_css_metadata_free()`.

## Control Flow
The header has no implementation flow. Callers configure metadata on a stream, receive metadata layout in stream info, allocate buffers, queue them, and later free them.

## Dependencies
It depends on Linux `static_assert`, `type_support.h`, `ia_css_types.h`, and `ia_css_stream_format.h` for `enum atomisp_input_format`.

## Integration Points
`ia_css_stream_public.h` embeds `ia_css_metadata_config` in stream configuration and `ia_css_metadata_info` in stream info. `ia_css_pipe` stores continuous metadata buffers for RAW capture paths.

## Risks
The ABI-sensitive `struct ia_css_metadata` size is asserted only against itself, so external firmware layout assumptions still need coordinated validation. Incorrect format or stride calculations can desynchronize host metadata buffers from sensor embedded packets.

## Test/Build Signals
Build validates type availability and struct size expression. Runtime signals include successful embedded metadata capture, matching exposure IDs, and no buffer-size errors when metadata is queued.
