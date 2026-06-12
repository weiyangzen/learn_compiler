# Research: sources/linux/drivers/macintosh/rack-meter.c

## Purpose
`rack-meter.c` drives the front-panel CPU meter LEDs on Xserve G5/RackMac systems by feeding I2S/DBDMA sample buffers derived from per-CPU load.

## Important APIs/Data Structures
- `struct rackmeter_dma` contains DBDMA commands, a mark word, and two sample buffers.
- `struct rackmeter_cpu` holds delayed work and previous CPU idle/wall counters.
- `struct rackmeter` stores MacIO device, I2S/DMA mappings, DMA buffer, IRQ, LED intensity buffer, per-CPU workers, and pause state.
- `rackmeter_driver` is a `macio_driver` matching OF nodes named `i2s`.

## Control Flow
Probe locates `i2s-a` and its `lightshow` or virtual `sound` child, maps I2S and DBDMA resources, allocates a coherent DMA command/buffer block plus a page for LED intensities, configures I2S, starts looping DBDMA, starts per-CPU delayed work, and requests the DMA IRQ. Delayed work computes CPU load from cpustat deltas and writes 8 LEDs per CPU into `ubuf`, pausing DMA when both halves are zero. The IRQ reads the DBDMA mark and fills the next sample buffer by converting LED values into the bitstream consumed by the front panel.

## Dependencies
It depends on MacIO, OF resource/IRQ parsing, DBDMA definitions, DMA coherent allocation, kernel CPU accounting, delayed work, and PowerMac feature calls for I2S/GPIO setup.

## Integration Points
The driver registers on the MacIO bus and uses the platform's I2S hardware as a transport for the LED panel. It does not expose a userspace control API; behavior is automatic based on CPU load.

## Risks
The driver assumes one or two CPUs numbered 0 and 1 and does not handle CPU hotplug. Several resource paths bypass normal MacIO resource reservation because the I2S child is not its own MacIO device. Timing/register values are hardware magic constants. Stale DMA mark handling resets DMA only after repeated errors.

## Test/Build Signals
Build requires MacIO, DBDMA, and PowerMac support. Runtime validation includes successful `RackMeter initialized`, active front-panel meter changes with CPU load, no repeated stale IRQ warnings, and clean module removal/shutdown stopping work and DMA.
