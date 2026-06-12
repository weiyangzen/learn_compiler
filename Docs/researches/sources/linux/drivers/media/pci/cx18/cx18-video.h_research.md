# Research: sources/linux/drivers/media/pci/cx18/cx18-video.h

## Purpose
Declares the cx18 video-routing helper used to apply the active board input to the AV decoder.

## Important APIs/Data Structures
Declares `cx18_video_set_io(struct cx18 *cx)`.

## Control Flow
No control flow is present; it is a declaration-only header.

## Dependencies
Requires `struct cx18` to be visible to translation units that include this header.

## Integration Points
Included by video/input setup code and implemented by `cx18-video.c`.

## Risks
Any signature drift between declaration and implementation would break builds. The minimal header provides no inline validation or abstraction around routing failures.

## Test/Build Signals
Compile coverage confirms the declaration is usable from callers. Runtime behavior is covered by video input routing tests or manual capture from each input.
