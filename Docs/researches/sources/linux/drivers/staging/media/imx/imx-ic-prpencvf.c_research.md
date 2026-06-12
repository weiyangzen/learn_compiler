# Research: sources/linux/drivers/staging/media/imx/imx-ic-prpencvf.c

## Purpose
`imx-ic-prpencvf.c` implements the i.MX Image Converter PRP encoder/viewfinder capture subdevice. It receives frames from PRP, performs resizing, colorspace conversion, optional rotation/flip, and writes frames to a capture video device through IPU IDMAC channels.

## Important APIs/data structures
- `struct prp_priv` stores pads, capture video device, IPU IC/IDMAC resources, active buffers, underrun/rotation buffers, source/sink links, formats, controls, IRQ/timer state, stream count, and frame sequence.
- `prp_channel[]` maps encoder/viewfinder tasks to output and rotation IDMAC channels.
- `imx_ic_prpencvf_ops` exports task ops for both `IC_TASK_ENCODER` and `IC_TASK_VIEWFINDER`.
- V4L2 controls expose horizontal flip, vertical flip, and rotation.
- EOF and NFB4EOF IRQ handlers complete buffers and mark recoverable frame errors.

## Control flow
Task init allocates private state, initializes locks/timer/pads, and registers sink/source pads. On subdev registration, it initializes default formats, creates and registers an attached capture video device, and installs controls. Link setup requires a V4L2 subdev on the sink pad and a video device on the source pad. Format setting validates IPU YUV/RGB formats, aligns sink/source sizes, enforces IC downscale limits, propagates colorimetry, and rejects active changes while streaming. Control changes compute `ipu_rotate_mode` and reject rotation changes that would require format realignment while streaming.

Streaming start obtains IPU IC and IDMAC resources, allocates an underrun buffer, sets up either direct output or a three-channel rotation pipeline, requests NFB4EOF and EOF IRQs, starts the upstream subdev, and arms an EOF timeout timer. EOF interrupts complete the current vb2 buffer, fetch the next capture buffer or underrun buffer, program the next DMA address, select the next IPU buffer, and refresh the timeout. Stop waits for a final EOF, stops upstream, frees IRQs, tears down channels/buffers, returns active buffers with error state, deletes the timer, and releases IPU resources.

## Dependencies
The file depends on V4L2 subdev/media/control APIs, vb2 DMA-contig through i.MX capture helpers, i.MX media format/capture/DMA helpers, IPUv3 IC/IDMAC/CPMEM APIs, interrupt handling, timers, and rotation helpers from `media/imx.h`.

## Integration points
`imx-ic-common.c` uses this implementation for PRPENC and PRPVF IC tasks. It connects upstream to PRP and downstream to an internally created capture device. It is the point where media graph streaming becomes memory-backed captured frames.

## Risks
The streaming setup has many resource stages; error paths must unwind IDMAC, IC, IRQ, DMA buffers, and active vb2 buffers in the correct order. EOF timeout is fatal to the capture device and indicates stream restart is needed. Rotation uses intermediate buffers and swaps dimensions, so format alignment and sizeimage must be kept consistent. Missing queued buffers use an underrun buffer, which prevents DMA faults but can hide userspace starvation.

## Test/build signals
Build requires IPUv3 and i.MX media helpers. Runtime signals include capture video device registration, successful link setup to PRP and video node, valid rotation/flip controls, streaming with EOF IRQs completing buffers, NFB4EOF marking only affected frames as errors, and clean stop without EOF timeout.
