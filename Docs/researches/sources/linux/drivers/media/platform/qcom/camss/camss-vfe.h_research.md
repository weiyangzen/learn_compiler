# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe.h

## Purpose

This header defines the shared VFE object model and public interfaces used by CAMSS core, generation-specific VFE implementations, and video-node code.

## Important APIs/Data Structures

- Pad constants define a two-pad VFE line: `MSM_VFE_PAD_SINK`, `MSM_VFE_PAD_SRC`, and `MSM_VFE_PADS_NUM`.
- `enum vfe_output_state` models output lifecycle from off/reserved through single, continuous, idle, stopping, and on states.
- `enum vfe_line_id` identifies RDI0, RDI1, RDI2, PIX, and no-line mappings.
- `struct vfe_output` stores WM indices, active/pending buffers, frame-drop state, gen1/gen2 state unions, sequence number, wait flags, and completions.
- `struct vfe_line` combines a V4L2 subdevice, media pads, sink/source formats, crop/compose rectangles, video node, output state, and supported format table.
- `struct vfe_hw_ops` is the generation-neutral hardware callback table.
- `struct vfe_isr_ops` is the interrupt-event callback table used by concrete VFE ISRs.
- `struct vfe_subdev_resources` captures per-instance capabilities such as lite mode, line count, power domain, VBIF, ops, and format tables.
- `struct vfe_device` is the top-level runtime state for a VFE instance.

## Control Flow

The CAMSS platform driver allocates a `struct vfe_device`, fills it via `msm_vfe_subdev_init()`, and registers it through `msm_vfe_register_entities()`. Runtime control then flows through `vfe_get()`/`vfe_put()` for power, `vfe_enable*()`/`vfe_disable()` for streaming, VFE-specific `camss_video_ops` for queueing buffers, and ISR callbacks for buffer completion and reset/halt acknowledgement.

## Dependencies

The header pulls in Linux clock/spinlock types and V4L2/media-controller structures. It includes `camss-video.h` for video node and buffer types and `camss-vfe-gen1.h` for gen1 callback references, creating a tight interface relationship between shared and gen1-specific VFE code.

## Integration Points

`camss.c` uses the exported init/register/power and routing helpers. `camss-video.c` reaches VFE via `struct camss_video_ops`. Hardware-generation files export `vfe_ops_*` tables declared here. CSID or top-level interrupt paths can route buffer completion and register updates through `camss_buf_done()` and `camss_reg_update()` to VFE functions declared here.

## Risks

The header encodes fixed limits such as seven image masters, four line IDs, and two initial active buffers; new hardware with more lines or different WM layouts must update these contracts carefully. Shared state fields are used by both gen1 and gen2 paths but with different semantics. Include coupling with `camss-vfe-gen1.h` requires care to avoid circular-declaration problems.

## Test/Build Signals

Build signals are broad: almost every CAMSS VFE and video file compiles against this header. Runtime validation includes correct entity naming, WM mapping, buffer state transitions, reset/halt completions, and successful capture across gen1, v2, and gen3 hardware ops.
