# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-out.h

## Purpose
`vivid-kthread-out.h` declares the start/stop API for the shared video/VBI/metadata output generator thread.

## Important APIs/Data Structures
It exposes `vivid_start_generating_vid_out(struct vivid_dev *dev, bool *pstreaming)` and `vivid_stop_generating_vid_out(struct vivid_dev *dev, bool *pstreaming)`. The stream pointer identifies the output substream being controlled.

## Control Flow
Output queue callbacks invoke these functions during `start_streaming` and `stop_streaming`. A single implementation multiplexes video, VBI, and metadata output timing.

## Dependencies
The header depends on external visibility of `struct vivid_dev` and `bool`; it does not include those definitions directly.

## Integration Points
Included by VBI output and metadata output support, plus the output thread implementation and video output code outside this subset.

## Risks
Wrong `pstreaming` pointers can corrupt sequence-start accounting or leave the shared thread running/stopped at the wrong time. Include-order assumptions can make standalone inclusion fragile.

## Test/Build Signals
Build checks catch missing declarations. Runtime checks are output queue start/stop combinations where one stream stops while others continue.
