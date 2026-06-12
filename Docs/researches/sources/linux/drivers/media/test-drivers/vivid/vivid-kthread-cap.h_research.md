# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-cap.h

## Purpose
`vivid-kthread-cap.h` publishes the start/stop entry points for the shared video/VBI/metadata capture generator thread.

## Important APIs/Data Structures
It declares `vivid_start_generating_vid_cap(struct vivid_dev *dev, bool *pstreaming)` and `vivid_stop_generating_vid_cap(struct vivid_dev *dev, bool *pstreaming)`. The `pstreaming` pointer identifies which stream flag, such as video, VBI, or metadata capture, is being started or stopped.

## Control Flow
Queue callbacks call the start function when a capture queue begins streaming and the stop function when it stops. The implementation uses `pstreaming` to share one kthread while maintaining per-stream sequence starts and active state.

## Dependencies
The header assumes `struct vivid_dev` and `bool` are already visible through includer context. It has no direct Linux includes.

## Integration Points
Included by VBI capture, metadata capture, and the capture-thread implementation; video capture code elsewhere also uses these prototypes.

## Risks
Passing the wrong stream flag pointer would route sequence accounting and shutdown behavior incorrectly. Signature changes require updates in all capture queue users.

## Test/Build Signals
Build failures show missing prototypes or type visibility issues. Runtime validation is shared capture streaming where stopping one stream leaves the thread alive if sibling capture streams remain active.
