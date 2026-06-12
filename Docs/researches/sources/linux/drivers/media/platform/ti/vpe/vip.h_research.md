# Research: sources/linux/drivers/media/platform/ti/vpe/vip.h

## Purpose

`vip.h` is the private interface and register-definition header for the TI VIP capture driver. It defines the object model used by `vip.c`, the VIP slice/port/channel constants, supported stream counts, parser/scaler/CSC register offsets, bit masks, and bus/data-path enumerations needed to program the capture hardware.

## Important APIs/Data Structures

- `enum vip_csc_state` describes CSC ownership and direction: unavailable, YUV-to-RGB, or RGB-to-YUV.
- `struct vip_buffer` wraps `vb2_v4l2_buffer` with queue linkage and a `drop` marker used by the capture drop queue.
- `struct vip_fmt` describes a capture format through fourcc, media-bus code, colorspace, coplanar layout, per-plane VPDMA format pointers, and cached `v4l2_format_info`.
- `struct vip_shared` contains state shared across VIP slices: common base address, VPDMA data, shared `v4l2_device`, slice pointers, and control handler.
- `struct vip_dev` models one VIP slice and holds the platform device, IRQ, register base, parser/scaler/CSC handles, ports, locks, and slice-local resource assignment state.
- `struct vip_port` models port A or B. It stores endpoint bus data, current and try media-bus formats, active format list, crop, subdevice/notifier state, scaler/CSC buffers, and resource flags.
- `struct vip_stream` models a V4L2 capture stream, including the video node, VPDMA list number, vb2 queue, buffer queues, channel-abort bookkeeping, reusable descriptor list, and overflow recovery work.
- `enum data_path_select`, `enum data_interface_modes`, and `enum sync_types` encode VIP datapath mux, bus-width, and sync-mode programming choices.

## Control Flow

- `vip.c` allocates `struct vip_shared` first, then creates two `struct vip_dev` slice objects and attaches `struct vip_port` objects for endpoints found in the graph.
- Port initialization populates `active_fmt[]`, `endpoint`, `mbus_framefmt`, coefficient buffers, and MMR ADB state before streams are opened.
- Stream allocation reserves a VPDMA hardware list and initializes the vb2 queue. Streaming then fills `desc_list`, updates channel bookkeeping, and reuses `write_desc` for descriptor write-back and DMA address updates.
- Register macros in this header are consumed by parser setup, parser IRQ handling, VIP reset/clock handling, CSC configuration, and scaler configuration.

## Dependencies

- Media headers for V4L2 controls, devices, events, ioctls, fwnode endpoint parsing, async notifier support, and videobuf2 DMA-contig queues.
- TI local headers `vpdma.h`, `vpdma_priv.h`, `sc.h`, and `csc.h`.
- Kernel platform, regmap, spinlock, mutex, workqueue, and DMA mapping types are pulled indirectly through source users and included media/kernel headers.

## Integration Points

- `vip.c` relies on these structs as its internal ABI; no symbols in this header are meant as a public userspace ABI.
- `struct vip_fmt` connects V4L2 fourcc/media-bus negotiation to VPDMA descriptor generation.
- VIP register definitions integrate direct MMIO programming with VPDMA ADB configuration descriptors for scaler/CSC MMR updates.
- The endpoint and notifier fields connect device-tree graph endpoints to V4L2 async subdevice binding.
- `VIP_VPDMA_BASE` gives the offset used by `vip.c` to derive the shared VPDMA register window from the mapped VIP base.

## Risks

- `VIP_MAX_ACTIVE_FMT` must remain at least as large as `vip_formats[]`; the comment explicitly warns that format-table changes require updating this value.
- Channel offset constants for slice 2, port B, multiplexed streams, and RGB/YUV variants are hardware-specific. Wrong values route DMA to the wrong client.
- The register macros are raw offsets and bit definitions; incorrect mask/shift use in source code can silently program invalid parser or datapath state.
- `VIP_CAP_STREAMS_PER_PORT` and VPDMA channel bookkeeping arrays allow many theoretical streams, but `vip.c` currently creates only stream 0 for the supported endpoint modes.
- Shared-vs-slice ownership is subtle: `vip_shared` owns common VPDMA and V4L2 state, while `vip_dev` owns parser/scaler/CSC instances per slice.

## Test/Build Signals

- Build signal: consumers should compile with no duplicate or missing register/macro definitions when `vip.c` includes this header alongside `vpdma_priv.h`.
- Functional signal: successful format enumeration, parser setup, VPDMA descriptor creation, and interrupt handling show that the struct fields and register constants match `vip.c` expectations.
- Device-tree signal: valid parallel or BT.656 endpoints should populate `struct vip_port.endpoint` and create video nodes.
- Regression signal: changes to format counts, stream counts, register offsets, or channel offsets should be validated with capture on both slices and both ports.
