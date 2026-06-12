# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame.h

## Purpose
This header declares frame metadata, allocation, plane initialization, comparison, padding, and DMA configuration helpers for CSS runtime image buffers.

## Important APIs/data structures
Key APIs include `ia_css_frame_info_set_width()`, `ia_css_frame_info_set_format()`, `ia_css_frame_info_init()`, `ia_css_frame_check_info()`, `ia_css_frame_init_planes()`, `ia_css_frame_free_multiple()`, `ia_css_frame_allocate_with_buffer_size()`, `ia_css_frame_is_same_type()`, `ia_css_dma_configure_from_info()`, and `ia_css_frame_pad_width()`. The main data structures are `struct ia_css_frame`, `struct ia_css_frame_info`, and `struct dma_port_config` from included public headers.

## Control flow
Callers first populate `ia_css_frame_info`, then allocate/init frames or configure DMA ports from that info. Format-specific plane details are delegated to `frame.c`.

## Dependencies
The header depends on CSS frame format/public type declarations, general CSS types, and `dma.h`. Allocation implementation further depends on HMM and frame-layout helpers.

## Integration points
Pipeline stage creation allocates output and VF frames through this interface. ISYS and DMA setup use frame info to derive padded widths and memory transfer parameters.

## Risks
The API exposes functions that assume valid non-null pointers in implementation paths. Format-specific layout and padding must stay aligned with ISP/SP expectations or buffer sizes and DMA strides can diverge.

## Test/build signals
Build coverage should catch changes to frame format enums and DMA config layout. Runtime validation should allocate every supported format, initialize planes, free multiple frames, and verify DMA stride against padded width.
