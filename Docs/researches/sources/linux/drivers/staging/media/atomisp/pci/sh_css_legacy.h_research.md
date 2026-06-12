# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_legacy.h

## Purpose
`sh_css_legacy.h` preserves older CSS pipe APIs and pipe identifiers used by compatibility paths in the AtomISP driver.

## Important APIs/Data Structures
The file defines `enum ia_css_pipe_id` with preview, copy, video, capture, YUV post-processing, and count entries. It defines `struct ia_css_pipe_extra_config` for legacy pipe feature switches such as raw binning, YUV downscaling, high speed, DVS 6-axis, reduced pipe, fractional downscaling, and VF post-processing disable. It declares pipe creation/default helpers, pipe-ID conversion, black-frame/FPN setup, and continuous-capture control.

## Control Flow
There is no implementation flow. The API shape supports creating a pipe with extra legacy options, deriving a pipe ID from a temporary pipe, setting a deprecated black frame, and toggling ISP2400 continuous capture behavior.

## Dependencies
The header includes `type_support.h`, CSS error/types headers, and public frame, pipe, and stream APIs. It relies on those headers for `struct ia_css_pipe_config`, `struct ia_css_pipe`, `struct ia_css_stream`, and `struct ia_css_frame`.

## Integration Points
`sh_css_internal.h` includes this header, making legacy pipe IDs and extra config visible to private CSS structures and parameter allocation arrays. `sh_css_params.c` implements or uses some declared legacy behavior, notably `sh_css_set_black_frame()`.

## Risks
The pipe ID enum is used in array dimensions and ABI-like structures, so changing order or count affects many private maps. Deprecated APIs can still influence parameter state, especially FPN black-frame handling.

## Test/Build Signals
Build signals are successful compilation of legacy API users and array dimensions tied to `IA_CSS_PIPE_ID_NUM`. Runtime signals include creating legacy-configured pipes and using FPN/continuous-capture paths without parameter-map corruption.
