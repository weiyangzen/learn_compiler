# Research: sources/linux/drivers/media/pci/intel/ipu3/ipu3-cio2.h

## Purpose
This header defines the register map, constants, and core state structures used by the IPU3 CIO2 capture driver. It is the hardware contract for `ipu3-cio2.c`, including CSI receiver registers, interrupt bits, DMA channel registers, FBPT layout, queue sizing, and media/vb2 object containers.

## Important APIs/data structures
Key constants include device identity (`CIO2_NAME`, `CIO2_PCI_ID`, `CIO2_DMA_MASK`), image bounds, port and DMA limits, media pad indexes, CSI timing coefficients, and register/bit-field macros for CSIRX, MIPIBE, IRQCTRL, PBM, LTR, and CDMA. Important structures are `struct cio2_csi2_timing`, `struct cio2_buffer`, `struct csi2_bus_info`, `struct cio2_queue`, `struct cio2_device`, and the packed `struct cio2_fbpt_entry`. Inline helpers convert file/vb2 handles into `struct cio2_queue`.

## Control flow
The header does not execute code beyond simple container helpers, but it shapes all control flow in the implementation. Probe allocates `struct cio2_device`; queue setup initializes `struct cio2_queue`; vb2 buffer callbacks populate `struct cio2_buffer`; hardware programming writes the register offsets defined here; interrupt handling decodes bits defined here; and DMA fetch uses `struct cio2_fbpt_entry` exactly as described.

## Dependencies
It depends on Linux DMA, mutex, page, kernel, and type headers plus media-device, media-entity, V4L2 async/device/subdev, and videobuf2 core/V4L2 headers. Its consumers need matching packed layout and register definitions for the target CIO2 hardware.

## Integration points
The header is directly included by `ipu3-cio2.c`. Its structures connect Linux media-controller objects, V4L2 subdev/video nodes, vb2 queues, PCI device state, and CIO2 DMA hardware tables. The FBPT and register macros are the integration layer between software buffer management and CIO2 silicon.

## Risks
Any incorrect register offset, bit mask, packed struct layout, or queue-size computation can break hardware programming or DMA memory interpretation. `CIO2_MAX_BUFFERS` is derived from page size and FBPT entry dimensions, so assumptions about page size and packed structure size are important. The FBPT entry has overlapping union views; writers must initialize the right subentry fields before setting VALID.

## Test/build signals
Compile-time signals include successful build of `ipu3-cio2.c` with this header and no packed-layout or macro type warnings. Runtime signals are successful hardware initialization, interrupt decoding, and vb2 buffer completion, because those paths exercise almost every register and structure defined here.
