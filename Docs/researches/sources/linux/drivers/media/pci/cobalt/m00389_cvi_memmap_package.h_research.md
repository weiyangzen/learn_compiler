# Research: sources/linux/drivers/media/pci/cobalt/m00389_cvi_memmap_package.h

## Purpose
Defines the FPGA CVI register block for input video frame dimensions, pass-through/freewheel control, and lock/error status.

## Important APIs/Data Structures
`struct m00389_cvi_regmap` includes control, frame width/height, freewheel period, error color, and status. Bit masks cover enable, hsync/vsync polarity, lock, and error.

## Control Flow
No executable flow exists. Streaming code programs frame size and enables/disables CVI, while IRQ code checks lock before marking video stable.

## Dependencies
Depends on hardware register offsets and `uint32_t` type availability.

## Integration Points
Addressed through `COBALT_CVI(cobalt, channel)`. Used by `cobalt_start_streaming`, `cobalt_stop_streaming`, `cobalt_dma_stream_queue_handler`, and log-status diagnostics.

## Risks
Incorrect width/height or enable sequencing can prevent lock or produce bad frames. Status interpretation is part of the unstable-frame recovery state machine.

## Test/Build Signals
Runtime signals include CVI lock in `VIDIOC_LOG_STATUS`, correct frame dimensions, and buffers transitioning from error during unstable input to done when locked.
