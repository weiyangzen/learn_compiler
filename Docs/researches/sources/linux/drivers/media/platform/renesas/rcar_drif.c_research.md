# Research: sources/linux/drivers/media/platform/renesas/rcar_drif.c

## Purpose
This file implements the Renesas R-Car Gen3 DRIF SDR capture driver. It exposes a V4L2 SDR device, binds to a tuner subdevice, configures one or two bonded DRIF channels, receives samples through cyclic DMA, and copies completed hardware buffers into userspace vb2 buffers.

## Important APIs/data structures
- Register and bit macros define DRIF mode, control, status, interrupt, FIFO, and receive-data registers.
- `struct rcar_drif_format` describes SDR pixel format, buffer size, bit length, word count, and required channel count.
- `formats[]` supports `V4L2_SDR_FMT_PCU16BE`, `PCU18BE`, and `PCU20BE`.
- `struct rcar_drif`, `struct rcar_drif_sdr`, `struct rcar_drif_hwbuf`, and `struct rcar_drif_frame_buf` split per-channel hardware state from the shared SDR/V4L2 state.
- `rcar_drif_start_streaming()` and `rcar_drif_stop_streaming()` implement vb2 stream lifecycle.
- `rcar_drif_dma_complete()` coordinates cyclic DMA callbacks, bonded-channel synchronization, overflow handling, and vb2 buffer completion.
- `rcar_drif_notify_*()` bind the tuner subdevice and register the SDR video node after async completion.

## Control flow
Probe creates a per-channel object, gets the `fck` clock, maps registers, and checks optional bonding. A secondary bonded channel records itself and returns; the primary allocates shared `struct rcar_drif_sdr`, links both channels when available, counts enabled channels, and initializes the SDR device. SDR probe chooses a default format based on available channels, initializes locks and a vmalloc-backed SDR vb2 queue, registers the V4L2 device, parses the tuner endpoint and endpoint sync polarity, and registers the async notifier.

When streaming starts, the driver enables clocks for current channels, writes MDR defaults and format-specific bit length/word count, computes per-channel hardware buffer size, requests DMA channels, allocates coherent cyclic buffers, resets and queues each channel, clears status, enables DRIF DMA interrupts, enables receive, and resets produced sequence count. Each DMA callback marks its channel buffer complete, waits for the paired channel in two-channel mode, detects overflow, removes a userspace buffer if available, copies channel hardware buffers into it, sets timestamp/sequence/payload, and completes it. Stop disables receive, terminates DMA, returns queued buffers as errors, frees coherent buffers and DMA channels, and disables clocks.

## Dependencies
The implementation depends on platform devices, OF properties and graph endpoints, clk, DMAengine cyclic slave DMA, coherent DMA allocation, vmalloc-backed videobuf2 queues, V4L2 SDR/tuner ioctls, V4L2 async notifiers, V4L2 controls, fwnode property parsing, and MMIO polling.

## Integration points
The driver binds to `renesas,rcar-gen3-drif`. Device tree can define `renesas,bonding`, `renesas,primary-bond`, and endpoint `sync-active`. A tuner subdevice supplies frequency/tuner operations and controls, which are forwarded through the SDR video node. Userspace interacts through V4L2 SDR capture ioctls and vb2 streaming.

## Risks
Bonded-channel probing is order-sensitive and can defer until the paired platform device is available. Two-channel DMA completion relies on `dma_lock`, paired buffer status bits, and `sdr->produced` modulo hardware buffer count; races or missed callbacks can desynchronize sample pairing. Hardware buffers are copied into vmalloc vb2 buffers, adding CPU cost. If userspace queues too slowly, samples are dropped and sequence gaps occur. Suspend/resume are placeholders, so active capture across system sleep is not implemented.

## Test/build signals
Build signals include successful compilation against DMAengine, V4L2 SDR, and vb2 vmalloc APIs. Runtime signals include successful bonded or single-channel probe, tuner async binding, SDR node registration, supported format negotiation, cyclic DMA callbacks, monotonic sample sequence numbers, overflow reporting through error buffer states, clean stream stop with DMA termination, and no probe deferral once both bonded nodes exist.
