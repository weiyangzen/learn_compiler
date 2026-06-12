# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_video.c

## Purpose
`vsp1_video.c` implements VSP1 V4L2 video nodes backed by RPF/WPF entities. It owns userspace format ioctls, vb2 queues, buffer DMA tracking, media-pipeline construction, display-list execution, frame completion, stream-on/off, and suspend/resume behavior for memory pipelines.

## Important APIs/Data Structures
Public APIs are `vsp1_video_create()`, `vsp1_video_cleanup()`, `vsp1_video_suspend()`, and `vsp1_video_resume()`. Core static components include `vsp1_video_queue_qops`, `vsp1_video_ioctl_ops`, `vsp1_video_fops`, and media link validation. `struct vsp1_video` and `struct vsp1_vb2_buffer` are declared in `vsp1_video.h`. The file uses `struct vsp1_pipeline`, `struct vsp1_rwpf`, display-list managers, and V4L2 multi-plane formats.

## Control Flow
Format ioctls normalize FourCCs, colorimetry, subsampling, stride alignment, plane sizes, and busy-state restrictions. `streamon` obtains or creates a graph-derived pipeline, starts the media pipeline, validates remote subdev format, then starts vb2. Buffer queueing stores DMA addresses and marks readiness; when all required RPF/WPF buffers are ready, it builds/commits display lists and starts hardware. Frame-end completion returns buffers, updates next DMA addresses, stops or restarts the single-shot pipeline, and wakes waiters. Stream-off clears readiness, stops hardware when the last stream stops, releases cached stream config and partition tables, returns pending buffers, and drops pipeline references.

## Dependencies
The file depends on media graph traversal, V4L2 file/ioctl/subdev APIs, vb2 DMA-contig memory, VSP1 entity/display-list helpers, RPF/WPF/UDS/HGO/HGT/BRx helpers, and pipeline state APIs.

## Integration Points
RPF/WPF factories attach video nodes through `rwpf->video`. Entity configuration callbacks from RPF/WPF/SRU/UDS/etc. are invoked while composing display lists. Userspace sees these nodes as V4L2 capture/output multi-plane devices with media-controller links.

## Risks
Pipeline graph validation is complex and rejects loops, missing outputs, chained UDS, and invalid branches. Buffer readiness bit assignments must match pipeline inputs. Cached stream configuration must be invalidated after resume. Partition-chain allocation failures can produce incomplete frames. Stride alignment is undocumented but required to avoid corruption.

## Test/Build Signals
Build with V4L2, media controller, and vb2 DMA-contig. Runtime tests should cover format enumerate/try/set, stream-on ordering across multiple nodes, crop/scale/compose pipelines, partitioned Gen3+ frames, suspend/resume while streaming, stream-off cleanup, and no timeout in `vsp1_pipeline_stop()`.
