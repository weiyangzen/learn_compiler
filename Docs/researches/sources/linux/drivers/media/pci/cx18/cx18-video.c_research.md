# Research: sources/linux/drivers/media/pci/cx18/cx18-video.c

## Purpose
Routes the active cx18 board video input into the AV decoder subdevice.

## Important APIs/Data Structures
The file provides `cx18_video_set_io(struct cx18 *cx)`. It reads `cx->active_input`, `cx->card->video_inputs`, and uses each input's `video_input` selector.

## Control Flow
The function selects the active input index and issues a V4L2 subdevice `video.s_routing` call to `cx->sd_av`, with the board-specific video input and zeroed output/config arguments.

## Dependencies
Depends on cx18 core driver structures, `cx18-video.h`, `cx18-cards.h`, and the V4L2 subdevice routing API.

## Integration Points
Called by input-selection or capture setup paths to make the decoder follow `cx->active_input` before streaming.

## Risks
There is no local bounds check on `active_input`; callers must ensure it is valid for the board's `video_inputs` table. Routing errors from the subdevice call are ignored.

## Test/Build Signals
Build verifies V4L2 subdevice API compatibility. Runtime validation is correct video source selection across tuner/composite/S-video inputs.
