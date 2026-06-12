# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc57d.h

## Purpose
`clc57d.h` defines the NVC57D display core class subset present in this source file. It focuses on notifier binding, per-window capability bounds, and per-head output/color/timing/CRC/OLUT controls for a newer display generation.

## Important APIs/data structures
`NVC57D_SET_CONTEXT_DMA_NOTIFIER` binds notifier memory. Window methods at `0x1004`, `0x1008`, and `0x1010` with `0x80` stride advertise supported unrotated and rotated formats, maximum fetched pixels per line, ILUT/TMO-LUT allowance, scaler taps, and upscaling allowance.

Head methods use a `0x400` stride and include procamp color space/chroma LPF/dynamic range, output resource control, pixel clock frequency and configuration, maximum pixel clock, head usage bounds, raster timing, CRC DMA/control, and output LUT controls. CRC control can select window channels or core as the controlling channel and SOR/SF CRC sources. OLUT control defines interpolation, mirror, segmented/direct modes, size, DMA context, and offset.

## Control flow
The header contains no executable flow. Consumers program window and head capability/usage methods, configure timing and output resource fields, bind CRC/OLUT memory when used, then commit through display update mechanisms defined elsewhere. The indexed methods encode loops over windows or heads via `a`.

## Dependencies
There are no includes; the guard is `_clC57d_h_`. Semantically, the file depends on NVC57D display core method submission, per-window/per-head enumeration, notifier DMA memory, SOR CRC topology, pixel-clock management, and output LUT backing storage.

## Integration points
This header integrates with modeset and atomic state validation for NVC57D-class display hardware. Window usage bounds inform plane capability decisions, while head methods program output timing, color-processing policy, CRC capture, and output LUT resources.

## Risks
Window bounds are easy to misread as current state rather than capability limits. Incorrect scaler-tap or upscaling declarations can allow unsupported plane configurations. Pixel-clock and raster fields directly affect link timing. CRC source selection uses compact window/core and SOR/SF encodings; wrong values can collect CRCs from the wrong stage. OLUT size/mode/offset errors can corrupt output color.

## Test/build signals
Static signal is successful preprocessing. Runtime validation should include window capability reporting, rotated and unrotated format checks, scaler/upscaling limits, pixel-clock programming, raster modesets, procamp dynamic range and color-space changes, CRC capture, and OLUT programming.
