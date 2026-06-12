# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/frame/src/frame.c

## Purpose
This file implements CSS frame allocation, frame-info initialization, format-specific plane layout, buffer sizing, HMM-backed data allocation, type comparison, and DMA port configuration.

## Important APIs/data structures
Public functions include `ia_css_frame_allocate_from_info()`, `ia_css_frame_allocate()`, `ia_css_frame_free()`, `ia_css_frame_check_info()`, `ia_css_frame_init_planes()`, `ia_css_frame_pad_width()`, `ia_css_frame_info_init()`, `ia_css_frame_allocate_with_buffer_size()`, `ia_css_frame_is_same_type()`, `ia_css_dma_configure_from_info()`, `ia_css_frame_info_to_frame_sp_info()`, and `ia_css_frame_init_from_info()`. Internal helpers create plane layouts for single-plane, raw-packed, NV, YUV, RGB, and QPLANE6 frames.

## Control flow
Allocation creates a zeroed `ia_css_frame`, initializes format-specific planes to compute `data_bytes`, then allocates HMM memory. Free releases HMM data and the frame object. Plane initialization branches by `ia_css_frame_format`, with special alignment for RAW and NV12_TILEY. DMA configuration derives stride, elements per DDR word, and width from frame info.

## Dependencies
It depends on kernel math/bit helpers, `hmm` memory allocation, atomisp logging, ISP constants such as `HIVE_ISP_DDR_WORD_BYTES`, and frame public structures.

## Integration points
Pipeline stage creation relies on this file to allocate output/VF frames. SP communication uses its conversion helpers. DMA and ISYS code rely on matching stride calculations.

## Risks
There are visible source issues such as a duplicated `unsigned int stride;` declaration in `frame_init_single_plane()`, making build validation important. Format math is sensitive to padding, odd heights, raw bit depth, and tiled NV12 alignment.

## Test/build signals
A compile of this subset should catch declaration defects. Runtime tests should allocate/free each supported format, verify plane offsets and `data_bytes`, test invalid MIPI format rejection, and compare DMA stride against expected padded widths.
