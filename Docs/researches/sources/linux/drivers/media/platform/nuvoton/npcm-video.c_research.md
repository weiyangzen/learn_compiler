# Research: sources/linux/drivers/media/platform/nuvoton/npcm-video.c

## Purpose
This file implements a V4L2 capture driver for Nuvoton NPCM VCD and optional ECE hardware. It captures host display frames as RGB565 or compressed HEXTILE and can report changed rectangles for differential capture.

## Important APIs/data structures
`struct npcm_video` owns regmaps for GCR/GFXI/VCD, V4L2/vb2 objects, active/detected timings, queued buffers, flags, source DMA frame buffer, ECE state, pixel format, rectangle lists, and capture command state. `struct npcm_ece` tracks optional compression resources. `struct npcm_video_buffer`, `rect_list`, and `rect_list_info` manage queued buffers and changed-rectangle metadata. Supported formats are RGB565 and optional HEXTILE.

## Control flow
Probe allocates driver state, maps VCD registers, gets reset and syscon regmaps, initializes IRQ/DMA/ECE, and registers the V4L2 video device. Opening the first file starts hardware, allocates the source frame buffer, detects resolution, configures VCD, and initializes ECE if available. Streaming starts a VCD capture/compare command. The threaded IRQ handles frame completion by copying raw pixels or invoking ECE per changed rectangle, completes the vb2 buffer, and starts the next frame; it also reports source-change events on resolution changes and recovers from FIFO warnings. Release of the last file stops hardware and frees capture state.

## Dependencies
The driver depends on V4L2, vb2 DMA-contig, regmap, reset controls, reserved memory setup, syscon phandles `nuvoton,sysgcr` and `nuvoton,sysgfxi`, an optional `nuvoton,ece` phandle, and UAPI controls from `uapi/linux/npcm-video.h`.

## Integration points
It registers a single V4L2 capture node with DV timing ioctls, source-change events, NPCM capture-mode and rectangle-count controls, and MMAP/DMABUF vb2 queues. Device-tree compatibles are `nuvoton,npcm750-vcd` and `nuvoton,npcm845-vcd`.

## Risks
Probe uses manual allocation for `struct npcm_video` and several early error paths return without explicit free, so lifecycle ownership should be reviewed. `of_reserved_mem_device_init` failure is not checked, and DMA mask failure logs but does not immediately return before later initialization. HEXTILE paths depend on ECE availability and correct rectangle-offset accounting. Resolution-change handling sets queue error, so userspace must re-query timings and restart cleanly.

## Test/build signals
Build requires `CONFIG_VIDEO_NPCM_VCD_ECE`. Runtime signals include `NPCM video driver probed`, correct `VIDIOC_QUERYCAP`, RGB565/HEXTILE format enumeration based on ECE availability, DV timing query/set, source-change events on resolution changes, vb2 buffer completion, and rectangle-count control updates on dequeue.
