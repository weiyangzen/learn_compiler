# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_pipe.h

## Purpose
`vsp1_pipe.h` declares the shared pipeline contract for the VSP1 driver. It exposes format metadata, pipeline state, per-slice partition data, pipeline lifecycle APIs, alpha propagation, partition calculation, format enumeration, and color-space adjustment.

## Important APIs/Data Structures
`struct vsp1_format_info` maps V4L2 FourCCs to media bus codes, VSP1 hardware format values, byte-swap flags, plane counts, bits-per-plane, component swap flags, subsampling, and alpha presence. `enum vsp1_pipeline_state` models stopped/running/stopping. `struct vsp1_partition` stores per-entity rectangles for RPFs, UDS sink/source, SRU, and WPF. `struct vsp1_pipeline` embeds `media_pipeline`, locks, wait queue, frame-end callback, reference count, stream and buffer readiness counters, entity pointers, ordered entity list, cached stream display-list body, partition table, and underrun count.

## Control Flow
Callers initialize with `vsp1_pipeline_init()`, build entity links externally, run with `vsp1_pipeline_run()`, stop with `vsp1_pipeline_stop()`, and reset/release with `vsp1_pipeline_reset()`. Frame-end callbacks and partition helpers are invoked by video or VSPX execution code. The dynamic debug macro routes pipeline dumps to either dynamic debug, normal debug, or a compile-time no-op.

## Dependencies
The header depends on Linux `kref`, list, spinlock, wait queue, dynamic debug, and media entity types. It forward-declares display-list and RWPF structures to avoid heavier includes.

## Integration Points
RPF, WPF, UDS, SRU, video node, DRM/display, and VSPX code use this header as the common pipeline ABI. The ordered `entities` list is a critical integration point for stream configuration and partition propagation.

## Risks
`struct vsp1_pipeline` has mixed IRQ and mutex-protected state; callers must respect lock expectations. `buffers_ready` encodes WPF at bit 0 and RPFs shifted by one, so incorrect `pipe_index` assignment can deadlock streaming. Changing `struct vsp1_format_info` semantics affects format validation, memory layout, and register programming across multiple files.

## Test/Build Signals
Compile errors in most VSP1 units will reveal signature drift. Runtime coverage should include multi-input pipelines, display pipelines with LIF, UDS/SRU partition paths, dynamic-debug pipeline dumps, and suspend/resume restart behavior.
