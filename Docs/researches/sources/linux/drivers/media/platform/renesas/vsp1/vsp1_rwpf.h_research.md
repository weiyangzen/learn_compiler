# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_rwpf.h

## Purpose
`vsp1_rwpf.h` defines the shared representation for VSP1 read and write pixel formatters and declares their creation, control, stop, and subdevice-operation APIs.

## Important APIs/Data Structures
Macros define `RWPF_PAD_SINK`, `RWPF_PAD_SOURCE`, and minimum dimensions. `struct vsp1_rwpf_memory` stores up to three DMA addresses. `struct vsp1_rwpf` embeds `vsp1_entity`, a V4L2 control handler, its video node, active multi-plane format, format metadata, BRx input index, alpha and alpha-multiplier state, WPF output-format cache, flip/rotation controls and state, current memory addresses, writeback flag, and display-list manager. Inline helpers convert from subdev/entity to RWPF. Public declarations include `vsp1_rpf_create()`, `vsp1_wpf_create()`, `vsp1_wpf_stop()`, `vsp1_rwpf_init_ctrls()`, and `vsp1_rwpf_subdev_ops`.

## Control Flow
The header has no executable flow, but the embedded `flip` structure is central to WPF control flow: user controls update pending flip state, frame configuration promotes it to active state, and partition code uses it for memory offsets. `mem` is filled by video buffer queueing or VSPX job preparation before entity configuration writes addresses.

## Dependencies
It depends on VSP1 core and entity definitions plus V4L2 controls/subdev/media types. It forward-declares display-list manager and video structures.

## Integration Points
RPF and WPF implementations share this structure. `vsp1_video.c` stores buffer DMA addresses in `mem`, binds a `vsp1_video`, and uses `fmtinfo` for validation. VSPX uses RPF0 and WPF0 through this same object model.

## Risks
This structure mixes state from V4L2 controls, hardware display lists, queued buffers, and graph topology. Locking discipline is split between entity mutexes, video locks, and flip spinlock. Changing field semantics can affect both input and output entities.

## Test/Build Signals
Build failures across RPF/WPF/video/VSPX reveal ABI drift. Runtime signals include correct alpha controls, DMA address programming, WPF writeback, rotation/flips, and multi-plane output.
