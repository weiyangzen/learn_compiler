# Research: sources/linux/drivers/media/pci/intel/ipu3/ipu3-cio2.c

## Purpose
This file implements the Intel IPU3 CIO2 PCI capture driver. It exposes four CSI-2 capture queues as V4L2 video nodes and bridge subdevices, binds remote camera sensors through the V4L2 async notifier, programs CIO2 CSI receiver and DMA registers, and moves frames through videobuf2 scatter-gather buffers.

## Important APIs/data structures
The local `formats[]` table maps supported raw media-bus codes to IPU3 fourcc values, MIPI data type, and bits per pixel. `cio2_find_format()` and `cio2_bytesperline()` normalize user and subdevice formats. Runtime state is held in `struct cio2_device`, `struct cio2_queue`, and `struct cio2_buffer` from the companion header. Frame DMA uses Frame Buffer Pointer Table entries initialized by `cio2_fbpt_*()` helpers and LOP pages allocated per vb2 buffer. The main exported module surface is the `pci_driver` registered by `module_pci_driver(cio2_pci_driver)`, while user-space APIs are V4L2 ioctl, vb2, subdev, media-controller, and event callbacks.

## Control flow
Probe calls `ipu_bridge_init()`, enables PCI/MSI/DMA, maps BAR0, allocates dummy FBPT/LOP memory, registers media and V4L2 devices, initializes all queues, requests the shared IRQ, and registers the async notifier. Firmware endpoint parsing discovers CSI-2 endpoints, creates async sensor matches, and records port/lane data in each queue when sensors bind. Streaming starts through vb2: `cio2_vb2_start_streaming()` resumes runtime PM, starts the media pipeline, calls `cio2_hw_init()` to calculate CSI timing and program receiver, MIPI backend, interrupts, PBM, LTR, and DMA, then starts the sensor. Interrupts clear CIO2 status, complete ready DMA buffers, send frame-sync events on start-of-frame, and log CSI/DMA errors. Stop and suspend paths disable the sensor, halt CIO2 DMA, return queued buffers, stop the pipeline, and handle runtime/system PM; resume rearranges queued FBPT entries before restarting hardware.

## Dependencies
The driver depends on Linux PCI, DMA coherent APIs, runtime PM, IRQ handling, V4L2/media-controller, V4L2 async/fwnode, videobuf2 DMA-SG, and the Intel IPU bridge namespace. It includes only `ipu3-cio2.h` locally. Hardware register definitions, queue sizes, and FBPT layout come from the header.

## Integration points
It integrates upward with `/dev/video*` capture nodes, `/dev/v4l-subdev*` bridge nodes, media graph links, and V4L2 frame-sync events. It integrates downward with remote sensor subdevices through async notifier binding, `v4l2_create_fwnode_links_to_pad()`, `v4l2_get_link_freq()`, and sensor `s_stream` calls. It imports the `INTEL_IPU_BRIDGE` namespace to instantiate ACPI/SSDB sensor and VCM nodes.

## Risks
The DMA/FBPT ring is sensitive to ordering and timing: `dma_wmb()` before VALID, interrupt-disabled queue programming, and dummy pages are all required to keep hardware from fetching invalid entries. Only one current queue is tracked in `cio2->cur_queue`, so concurrent streaming assumptions are narrow. Format validation is split between video ioctls and link validation; mismatched subdevice/video formats fail at pipeline start. CSI timing depends on remote link-frequency reporting. Error handling logs and clears many hardware conditions but does not attempt in-place recovery once streaming is active.

## Test/build signals
Build coverage comes from compiling the IPU3 CIO2 driver in the kernel media PCI tree with its V4L2, media-controller, vb2-dma-sg, PCI, and IPU bridge dependencies. Runtime smoke signals are successful PCI probe, media graph registration, sensor async completion, `VIDIOC_STREAMON`, frame-sync events, and buffer completion without CIO2/CSI error logs. Suspend/resume and runtime PM should be exercised while streaming because this file has nontrivial FBPT rearrangement logic.
