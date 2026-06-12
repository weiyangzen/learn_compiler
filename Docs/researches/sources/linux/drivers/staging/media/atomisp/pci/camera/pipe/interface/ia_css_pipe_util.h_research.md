# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_util.h

## Purpose
Declares small utility helpers for CSS pipe frame arrays and input-format bit-depth lookup.

## Important APIs/Data Structures
Declares `ia_css_pipe_util_pipe_input_format_bpp()`, `ia_css_pipe_util_create_output_frames()`, and `ia_css_pipe_util_set_output_frames()`. Uses `ia_css_pipe` and `ia_css_frame` arrays sized by CSS binary output-port limits.

## Control Flow
No executable flow in the header. Implementations read pipe stream configuration and initialize or assign frame-array entries.

## Dependencies
Depends on CSS pipe/frame declarations through the implementation headers.

## Integration Points
Used by binary descriptor builders to derive raw bit depth and prepare output frame pointer arrays.

## Risks
Index bounds are enforced by assertions in the implementation; callers must provide arrays with `IA_CSS_BINARY_MAX_OUTPUT_PORTS` entries.

## Test/Build Signals
Compile catches type changes. Runtime coverage comes from descriptor creation for stages with multiple output ports.
