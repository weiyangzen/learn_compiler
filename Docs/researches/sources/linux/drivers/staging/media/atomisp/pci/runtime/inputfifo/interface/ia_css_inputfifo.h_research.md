# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/inputfifo/interface/ia_css_inputfifo.h

## Purpose
This header declares host helpers for injecting frames and lines into the CSS input FIFO/streaming-to-MIPI path, primarily for memory-fed or test input flows.

## Important APIs/data structures
The API includes `ia_css_inputfifo_send_input_frame()`, `ia_css_inputfifo_start_frame()`, `ia_css_inputfifo_send_line()`, `ia_css_inputfifo_send_embedded_line()`, and `ia_css_inputfifo_end_frame()`. Inputs are channel ID, `atomisp_input_format`, one- or two-ppc selection, and 16-bit sample arrays.

## Control flow
Callers can send a whole frame in one call or manually bracket a frame with start/end calls and send regular or embedded lines between them.

## Dependencies
The header includes SP and ISP access headers plus stream format declarations. Implementation depends on event FIFO token emission and ISYS format conversion.

## Integration points
This interface feeds synthetic or memory-sourced image data into the same MIPI-like path that the input system consumes, integrating with `ia_css_isys_convert_stream_format_to_mipi_format()`.

## Risks
The API trusts caller-provided data arrays and widths. Channel IDs are expected to fit the four streaming-to-MIPI virtual channels managed by implementation state.

## Test/build signals
Build coverage validates SP/ISP include availability. Runtime tests should send full frames, incremental frames, embedded metadata lines, and two-ppc data for RGB/YUV420 formats.
