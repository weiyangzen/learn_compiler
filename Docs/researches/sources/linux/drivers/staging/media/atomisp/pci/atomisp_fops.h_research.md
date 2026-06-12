# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_fops.h

## Purpose
This header exposes the AtomISP V4L2 file-operation and vb2 operation contracts to the rest of the PCI driver.

## Important APIs/Data Structures
It declares `atomisp_qbuffers_to_css`, `atomisp_vb2_ops`, and `atomisp_fops`. It includes `atomisp_subdev.h`, so callers can pass `struct atomisp_sub_device` and use the video-pipe definitions required by the implementation.

## Control Flow
The header has no executable logic. The declared queue helper is called after stream start, during buffer queueing, and after CSS events to keep CSS queues filled. The operation tables are installed on video devices and vb2 queues during subdevice/video initialization.

## Dependencies
It depends on AtomISP subdevice definitions and V4L2/vb2 types provided through included headers. The implementation depends on CSS and HMM, but those dependencies are not exposed here.

## Integration Points
`atomisp_subdev.c` assigns `atomisp_vb2_ops` to the capture queue. Video-device setup uses `atomisp_fops` as the file operations table. `atomisp_ioctl.c` and CSS event paths rely on `atomisp_qbuffers_to_css` to push pending buffers after state changes.

## Risks
Because this is a narrow shared header, the main risk is signature drift: changing the queue helper or exported ops requires coordinated updates across video setup and ioctl/streaming paths. Including `atomisp_subdev.h` can also spread compile dependencies.

## Test/Build Signals
Build success confirms the exported operation tables and helper are visible to all users. Runtime validation is indirect through successful open, buffer queue, stream-on, poll/mmap, and ioctl operation on the capture video node.
