# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-out.h

## Purpose
Declares the output-side public API for vivid video support. It exposes output queue operations, format helpers, selection and pixel-aspect handlers, overlay/framebuffer handlers, output/audio-output ioctls, standard/timing setters, and stream-parameter getter.

## Important APIs/Data Structures
The header exports `vivid_vid_out_qops` and `vivid_update_format_out`. It declares mplane and single-planar format handlers, output selection handlers, output overlay format handlers, overlay enable/disable, framebuffer get/set, output enumeration/get/set, audio-output enumeration/get/set, `vivid_vid_out_s_std`, `vivid_vid_out_s_dv_timings`, and `vivid_vid_out_g_parm`.

## Control Flow
There is no executable flow. The header defines the functions the vivid core can register in output ioctl tables and the vb2 queue operation table used when output video nodes are initialized.

## Dependencies
Depends on V4L2 format, selection, framebuffer, output, audio-output, stream-parameter, and standard types, plus `struct vb2_ops` and local `struct vivid_dev` definitions available to including files.

## Integration Points
Included by `vivid-vid-out.c` and other vivid modules that need to refresh output format state after output, standard, or DV timing changes. It is the boundary between output implementation and vivid core registration.

## Risks
Prototype drift can leave ioctl tables with unavailable handlers. Since output and capture have similar function names, registering the wrong side would create confusing direction-specific V4L2 behavior.

## Test/Build Signals
Clean vivid build validates declarations against implementations. Runtime coverage comes from output format, selection, overlay, framebuffer, output routing, audio-output, standard, timing, and streaming tests.
