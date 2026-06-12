# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_util.c

## Purpose
Implements small CSS pipe utilities for input bit depth and output-frame array management.

## Important APIs/Data Structures
Implements `ia_css_pipe_util_pipe_input_format_bpp()`, `ia_css_pipe_util_create_output_frames()`, and `ia_css_pipe_util_set_output_frames()`. Uses `ia_css_pipe`, `ia_css_stream_config`, and `ia_css_frame`.

## Control Flow
The bit-depth helper asserts `pipe` and `pipe->stream`, then delegates to `ia_css_util_input_format_bpp()` using `pixels_per_clock == 2`. Frame-array creation clears all output ports; setting assigns a frame pointer at a checked index.

## Dependencies
Depends on `ia_css_pipe_util.h`, `ia_css_frame_public.h`, `ia_css_pipe.h`, `ia_css_util.h`, and `assert_support.h`.

## Integration Points
Used by binary descriptor builders and pipeline setup code that deals with CSS output ports.

## Risks
Bounds and non-NULL requirements are assertion-based. Wrong stream format or pixels-per-clock values propagate into descriptor raw bit depth.

## Test/Build Signals
Build validates CSS constants. Runtime coverage comes from descriptor setup across one-output and multi-output binaries.
