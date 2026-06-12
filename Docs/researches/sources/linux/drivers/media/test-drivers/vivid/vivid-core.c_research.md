# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-core.c

## Purpose
`vivid-core.c` is the core initialization, registration, dispatch, and cleanup file for the vivid virtual video test driver. It creates configurable vivid instances, detects enabled feature sets, initializes common state, creates vb2 queues, registers V4L2/media/CEC device nodes, dispatches shared ioctls to feature-specific modules, and tears instances down.

## Important APIs/Data Structures
The file declares many module parameters controlling instance count, requested device node numbers, node type bitmasks, input/output topology, planar API mode, allocator selection, cache hints, request support, crop/compose/scale mode, debug output, and error injection.

Global shared state includes `vivid_devs[]`, HDMI/S-Video connected-output menu strings, skip masks, output-to-instance mappings, and update workqueues. `vivid_ioctl_ops` is the broad ioctl table shared by video, VBI, SDR, radio, metadata, and touch nodes. `vivid_fops` and `vivid_radio_fops` provide file operations for queued and radio-style nodes.

Key helpers include `vivid_detect_feature_set()`, `vivid_set_capabilities()`, `vivid_disable_unused_ioctls()`, `vivid_create_queue()`, `vivid_create_queues()`, `vivid_create_devnodes()`, `vivid_create_instance()`, `vivid_probe()`, and `vivid_remove()`.

## Control Flow
Module initialization precomputes connected-output menu strings, registers a platform device and driver, and creates workqueues. Probe checks for the VGA8x16 font, sets the TPG font, clamps instance count, and calls `vivid_create_instance()` for each requested device.

Instance creation allocates `struct vivid_dev`, initializes media and V4L2 devices, detects the feature set from module parameters, sets capabilities, allocates TPG/scaling/EDID/timing resources, disables irrelevant ioctls, initializes defaults for formats, timings, tuner/radio/SDR/touch state, creates controls, initializes locks and active lists, creates vb2 queues, optionally allocates CEC adapters and starts the CEC thread, sets up control handlers, and registers all requested devnodes.

Removal unregisters media devices and every registered V4L2 device node, deinitializes framebuffer support, unregisters CEC adapters, stops the CEC thread, drops the V4L2 device reference, and clears `vivid_devs[]`. The V4L2 device release callback frees controls, buffers, EDID, TPG state, timing menus, and `struct vivid_dev`.

## Dependencies
The file depends on platform devices, V4L2 core/ioctl/fh/event APIs, videobuf2 vmalloc and dma-contig backends, V4L2 DV timings, the TPG font infrastructure, media controller, and many sibling vivid modules for actual per-node behavior.

## Integration Points
The ioctl dispatch layer routes calls to modules such as vivid video capture/output, VBI, SDR, radio, metadata, touch, controls, OSD, and CEC. `vivid_create_queue()` binds vb2 queues to qops supplied by sibling modules. `vivid_create_devnodes()` registers device nodes and media pads. CEC integration calls into `vivid-cec.c`, while Kconfig/Makefile decide whether that code is linked.

## Risks
The file has a large feature matrix, so module-parameter combinations can expose invalid topology or disabled ioctl mistakes. Registration and error paths are complex and must keep queue, device-node, CEC, media-controller, and V4L2-device lifetimes aligned. The `vivid_init()` error path appears to call `platform_driver_register()` in the `unreg_driver` label where unregistering would be expected, which is a suspicious cleanup risk in the listed source.

## Test/Build Signals
Build signals include successful compilation across vmalloc/dma-contig, CEC, OSD, media-controller, and request-support configurations. Runtime signals include creation of the requested `/dev/video*`, `/dev/vbi*`, `/dev/radio*`, `/dev/swradio*`, and touch nodes; correct capability bits; disabled ioctls matching topology; streaming through each enabled queue; request validation behavior; CEC adapter registration when enabled; and clean module unload.
