# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru.h

## Purpose

`rzg2l-cru.h` is the shared internal contract for the RZ/G2L CRU driver. It defines the device state, media subdevice state, format descriptors, DMA state machine, limits, and cross-file function declarations used by core, IP, and video modules.

## Important APIs/Data Structures

- `enum rzg2l_cru_dma_state` tracks stopped, starting, running, and stopping capture states.
- `struct rzg2l_cru_csi` tracks the async connection and bound upstream CSI subdevice.
- `struct rzg2l_cru_ip` stores the internal CRU image-processing subdevice, pads, notifier, and remote subdevice.
- `struct rzg2l_cru_ip_format` maps media-bus codes to CSI-2 data types, V4L2 pixel formats, image-converter output mode, and YUV/raw classification.
- `struct rzg2l_cru_info` provides per-SoC capabilities and operation callbacks.
- `struct rzg2l_cru_dev` is the central device object shared across all CRU source files.

## Control Flow

The header has no executable flow. Its declarations enable `rzg2l-core.c` to construct `struct rzg2l_cru_dev`, `rzg2l-ip.c` to register and control the processing subdevice, and `rzg2l-video.c` to register the capture node, manage vb2 buffers, start/stop hardware, and service interrupts.

## Dependencies

The header includes kernel reset and IRQ types plus V4L2 async/device/videobuf2 headers. It assumes media-controller and V4L2 subdev APIs selected by Kconfig.

## Integration Points

All CRU compilation units include this header. It is also the symbol boundary that allows the composite `rzg2l-cru.o` module to split platform, subdevice, and video queue logic while sharing locks, buffer arrays, format state, and callback prototypes.

## Risks

`struct rzg2l_cru_dev` combines fields protected by different locks (`mdev_lock`, `lock`, and `qlock`), so users of the header must respect the documented ownership. The hardware queue arrays have fixed sizes and defaults; code that changes `num_buf` must remain within the declared bounds. The header exposes pointers to active subdev state, so callers must observe V4L2 state-locking rules.

## Test/Build Signals

Build signals include successful cross-file type checking and no unresolved symbols when linking `rzg2l-cru.o`. Runtime signals include coherent DMA state transitions, media graph registration, vb2 queue operation, and compatible-specific callbacks invoked through `cru->info`.
