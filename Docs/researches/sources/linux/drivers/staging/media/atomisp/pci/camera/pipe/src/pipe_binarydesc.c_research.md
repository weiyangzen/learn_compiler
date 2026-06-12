# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_binarydesc.c

## Purpose
Builds CSS binary descriptors and related frame-info state for preview, video, capture, copy, scaler, GDC, DE, ANR, and LDC pipeline stages.

## Important APIs/Data Structures
Central objects are `ia_css_pipe`, `ia_css_binary_descr`, `ia_css_frame_info`, `u32_fract`, BDS factor tables, and CSS binary mode constants. Implements all descriptor builders from `ia_css_pipe_binarydesc.h`.

## Control Flow
A common offline initializer sets defaults, then each stage-specific function adjusts mode, online/two-ppc flags, frame formats, raw bit depth, BDS output info, DVS/DZ/TNR/DPC flags, fractional downscaling, and pipe version. Preview/video compute or force BDS factors. Primary selects high-quality staged modes for pipe version 2.6.1.

## Dependencies
Depends on Linux math/kernel helpers, CSS frame/pipe/util/debug headers, `sh_css_params.h`, `assert_support.h`, and `gdc_device.h`.

## Integration Points
Feeds CSS binary lookup and later pipeline stage creation. It translates user/sensor stream configuration into firmware binary selection constraints.

## Risks
Descriptor mutation is dense and mode-dependent. Bad frame dimensions or unsupported BDS ratios return `-EINVAL`; incorrect flags can select incompatible firmware. Several paths rely on assertions for non-NULL frame pointers.

## Test/Build Signals
Build validates CSS structures and constants. Runtime signals are successful binary selection for preview/video/capture modes, correct scaling output, and no BDS calculation failures for supported resolutions.
