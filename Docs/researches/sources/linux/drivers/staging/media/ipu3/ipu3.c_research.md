# Research: sources/linux/drivers/staging/media/ipu3/ipu3.c

## Purpose
This file is the IPU3 ImgU PCI/core driver. It handles PCI probe/remove, CSS and MMU initialization, dummy buffer allocation, CSS queue orchestration, interrupt handling, power transitions, and system/runtime PM coordination.

## Important APIs/Data Structures
- `imgu_node_map[]` maps ImgU video nodes to CSS queues.
- `css_queue_buf_size_map[]` defines fallback dummy-buffer sizes for output/stat queues.
- Dummy buffer helpers allocate, initialize, fetch, check, and clean internal buffers used when userspace does not provide all active-node buffers.
- `imgu_queue_buffers()` submits available real or dummy buffers to CSS queues.
- `imgu_s_stream()` starts/stops CSS streaming and hardware power.
- PCI callbacks `imgu_pci_probe()` and `imgu_pci_remove()` bind and tear down the device.
- ISR paths `imgu_isr()` and `imgu_isr_threaded()` handle CSS interrupts and complete buffers.

## Control Flow
Probe enables the PCI device, maps BAR space, initializes DMA/MMU/CSS state, requests interrupts, initializes video node state, and registers V4L2 devices. Streaming start powers hardware, starts CSS, and pushes initial buffers for the target pipe. The threaded ISR checks CSS completion, returns completed vb2 buffers, and queues replacements. Stop streaming drains firmware queues, stops CSS, returns pending buffers, and powers down. Suspend blocks queueing, stops active streaming, and records whether resume must restart.

## Dependencies
- Linux PCI, interrupt, DMA, runtime PM, and module infrastructure.
- Local CSS firmware/backend headers (`ipu3-css-fw.h`, `ipu3-css.h` via `ipu3.h`).
- Local DMA map and MMU support (`ipu3-dmamap.h`, `ipu3-mmu.h`).
- V4L2 registration and buffer completion functions from `ipu3-v4l2.c`.

## Integration Points
This file connects hardware ownership to the V4L2 layer: vb2 buffers become CSS buffers, CSS completions become V4L2 buffer-done events, and PCI PM controls when the V4L2 graph can stream. It also exports `imgu_queue_buffers()` and `imgu_s_stream()` for the V4L2 front end.

## Risks
Dummy buffer fallback is essential but risky: wrong size or queue selection can cause firmware DMA faults. Queueing is protected by coarse locks and suspend barriers; races here can produce lost completions or queueing during suspend. Error handling during probe has many partially initialized resources. The interrupt thread must distinguish real and dummy buffers before notifying vb2.

## Test/Build Signals
Build signals include successful module build and firmware name references. Runtime signals include PCI probe logs, firmware load, successful stream start/stop, interrupts completing buffers, queue drain on stop, and suspend/resume while streaming.
