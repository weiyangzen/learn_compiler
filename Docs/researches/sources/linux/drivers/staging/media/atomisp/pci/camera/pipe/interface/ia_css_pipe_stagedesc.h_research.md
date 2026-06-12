# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_stagedesc.h

## Purpose
Declares helpers for converting selected binaries, firmware blobs, or SP functions into CSS pipeline stage descriptors.

## Important APIs/Data Structures
Uses `ia_css_binary`, `ia_css_frame`, `ia_css_fw_info`, `ia_css_pipeline_stage_desc`, and `ia_css_pipeline_stage_sp_func`. Declares generic binary, firmware, and SP-function stage descriptor builders.

## Control Flow
No executable flow in the header. Implementations populate stage descriptors before stages are appended to a CSS pipeline.

## Dependencies
Depends on `ia_css_binary.h`, `ia_css_frame.h`, `ia_css_fw_info.h`, `ia_css_pipeline.h`, and `ia_css_pipeline_common.h`.

## Integration Points
Used after binary descriptor lookup and before pipeline construction/execution.

## Risks
Stage descriptors hold pointers to frames, binaries, and firmware. Lifetime must outlive pipeline execution.

## Test/Build Signals
Build validates pipeline type compatibility. Runtime signals include successful pipeline creation for binary stages, firmware stages, and SP-only stages.
