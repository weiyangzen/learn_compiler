# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_mipi.h

## Purpose
This header exposes MIPI frame-size calculation support used when configuring buffered sensor input and MIPI frame storage.

## Important APIs/Data Structures
The single API is `ia_css_mipi_frame_calculate_size(width, height, format, hasSOLandEOL, embedded_data_size_words, size_mem_words)`. It returns an error code and writes the frame size in 32-byte memory words.

## Control Flow
There is no local implementation. Callers pass stream dimensions and `enum atomisp_input_format`; the implementation calculates packetized frame storage requirements including optional SOL/EOL and embedded data.

## Dependencies
It includes `type_support.h`, `ia_css_err.h`, `ia_css_stream_format.h`, and `ia_css_input_port.h`.

## Integration Points
Stream creation uses this calculation for `ia_css_mipi_buffer_config` sizing and for deciding MIPI buffer allocation counts in buffered-sensor mode.

## Risks
Wrong bits-per-pixel or packet overhead assumptions cause under-allocation, frame truncation, or excess memory use. Format enum changes in platform headers must remain aligned with the implementation.

## Test/Build Signals
Compile checks are minimal. Runtime validation comes from MIPI buffered-sensor streams accepting calculated sizes and from no DMA overruns or truncated metadata/image buffers.
