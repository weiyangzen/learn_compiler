# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_stagedesc.c

## Purpose
Populates CSS pipeline stage descriptors for binary-backed stages, firmware-backed stages, and SP-function-only stages.

## Important APIs/Data Structures
Implements `ia_css_pipe_get_generic_stage_desc()`, `ia_css_pipe_get_firmwares_stage_desc()`, and `ia_css_pipe_get_sp_func_stage_desc()`. Main structure is `ia_css_pipeline_stage_desc`.

## Control Flow
Generic stages validate `stage_desc`, `binary`, and `binary->info`, then copy binary mode, input/output frames, and viewfinder frame. Firmware stages store firmware and explicit mode. SP-function stages clear binary/firmware, set function id, max input width, and only output port zero.

## Dependencies
Depends on `ia_css_pipe_stagedesc.h`, `assert_support.h`, and `ia_css_debug.h`.

## Integration Points
Called after binary selection and before CSS pipeline assembly.

## Risks
Generic path silently exits after logging on invalid arguments, leaving descriptor contents potentially stale. Output frame arrays must be correctly sized.

## Test/Build Signals
Build confirms pipeline descriptor type compatibility. Runtime signals are valid stage descriptors and successful pipeline start for all supported stage kinds.
