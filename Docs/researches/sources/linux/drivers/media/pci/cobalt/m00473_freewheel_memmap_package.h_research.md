# Research: sources/linux/drivers/media/pci/cobalt/m00473_freewheel_memmap_package.h

## Purpose
Defines the FPGA freewheel block used to generate placeholder timing/video when an input is unstable or missing.

## Important APIs/Data Structures
`struct m00473_freewheel_regmap` contains control, status, active/total length, data width, output color, and clock frequency. Bit masks cover enable, forced freewheel mode, and freewheel status.

## Control Flow
No executable flow exists. `cobalt_start_streaming` configures lengths and forces freewheel initially; `cobalt-irq.c` exits or re-enters freewheel based on video-measure and clock-loss status.

## Dependencies
Depends on FPGA register layout and Cobalt video timing calculations.

## Integration Points
Addressed through `COBALT_CVI_FREEWHEEL(cobalt, channel)`. It is central to input stabilization and error-frame suppression before valid video lock.

## Risks
Incorrect active/total lengths or clock frequency interpretation can cause bad timing and repeated unstable frames. State transitions must coordinate with CVI and clock-loss blocks.

## Test/Build Signals
Runtime validation includes clean startup with skipped first frames, freewheel status changes on cable disconnect/reconnect, and no permanent error buffers after stable input returns.
