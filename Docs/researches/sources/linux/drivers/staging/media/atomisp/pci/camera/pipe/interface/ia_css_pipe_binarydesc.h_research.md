# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_binarydesc.h

## Purpose
Declares helpers that populate CSS binary descriptors for pipeline stages.

## Important APIs/Data Structures
Works with `ia_css_pipe`, `ia_css_binary_descr`, `ia_css_frame_info`, and `u32_fract`. Declares descriptor builders for copy, VF post-processing, preview, video, YUV scaler, capture post-processing, primary, GDC, DE, ANR, LDC, and BDS factor calculations.

## Control Flow
No flow in the header. Callers supply pipe and frame-info state; implementations fill descriptors used to select firmware binaries.

## Dependencies
Depends on `<linux/math.h>`, `ia_css_types.h`, `ia_css_frame_public.h`, and `ia_css_binary.h`.

## Integration Points
Consumed by CSS pipeline construction code before binary lookup and stage assembly.

## Risks
Many APIs mutate input/output frame info as well as descriptors; callers must pass initialized frame structures and respect stage-specific NULL allowances.

## Test/Build Signals
Compilation catches descriptor API drift. Runtime validation is successful binary lookup for preview/video/capture configurations and correct BDS/fractional scaling behavior.
