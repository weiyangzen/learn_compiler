# Research: sources/linux/drivers/media/pci/cx88/cx88-core.c

## Purpose

This file provides the shared cx88 core services used by the analog video, ALSA, DVB, and Blackbird modules. It implements RISC DMA program construction, SRAM channel setup and diagnostics, common IRQ handling, wakeup and shutdown helpers, TV norm and scaling register programming, audio DMA start/stop support, V4L2 video-device initialization, and shared core reference management.

## Important APIs/Data Structures

- `cx88_risc_buffer()` and `cx88_risc_databuffer()` allocate coherent RISC memory and emit DMA instructions for fielded video or linear data buffers.
- `cx88_sram_channels[]` describes the hardware SRAM/DMA channels and is exported for other modules.
- `cx88_sram_channel_setup()` programs channel descriptor tables, command blocks, FIFO pointers, and counters for a selected SRAM channel.
- `cx88_print_irqbits()`, `cx88_core_irq()`, and `cx88_sram_channel_dump()` provide common interrupt and DMA diagnostics.
- `cx88_wakeup()` completes the head buffer of a DMA queue with timestamp, field, and sequence metadata.
- `cx88_shutdown()`, `cx88_reset()`, `cx88_set_scale()`, and `cx88_set_tvnorm()` program core hardware state.
- `cx88_vdev_init()`, `cx88_core_get()`, and `cx88_core_put()` manage shared V4L2 device setup and core lifetime across PCI functions.

## Control Flow

- RISC setup starts from a scatterlist, emits sync/write/jump instructions, and stores DMA-visible instruction memory in `struct cx88_riscmem`.
- Reset first shuts down DMA and interrupts, clears status registers, initializes all major SRAM channels, writes default video/FIFO/filter registers, and toggles onboard reset.
- TV norm changes check that relevant vb2 queues are idle, compute video decoder clocks and chroma subcarrier values, program PLL and format registers, update VBI packing, set default scaling, configure audio standard, notify I2C subdevices, and adjust control accessibility.
- Scaling computes horizontal delay/scale, active dimensions, vertical delay/scale, filter bits, S-video handling, interlacing, interpolation, and optional comb-filter disabling.
- Audio DMA start sets up downstream/upstream/RDS SRAM channels unless ALSA-owned downstream RISC DMA is already active; stop disables the audio DMA control register under the same guard.
- Core get searches the global device list by PCI bus/slot, claims resources, increments refcount if found, or creates a new core via `cx88_core_create()`. Core put releases resources and frees the shared core after the final user drops it.

## Dependencies

- Local dependencies come through `cx88.h` and register definitions used by the `cx_read`/`cx_write` style macros.
- Kernel dependencies include coherent DMA allocation, scatterlists, PCI MMIO resources, mutex/list/refcount management, delay functions, and interrupt status handling.
- Media dependencies include V4L2 norms, controls, video devices, videobuf2 queue state checks, and subdevice calls.
- This file depends on board data and creation from `cx88-cards.c` and on I2C/IR helpers referenced during core lifetime management.

## Integration Points

- Exported symbols are consumed by `cx88-video`, `cx88-vbi`, `cx88-alsa`, `cx88-dvb`, `cx88-blackbird`, and `cx88-mpeg`.
- V4L2 integration is centralized in `cx88_vdev_init()` and TV norm/scale helpers shared by analog and MPEG capture paths.
- DMA integration is common across video, audio, MPEG transport, and RDS paths through RISC and SRAM helpers.
- Subdevice integration occurs when TV norm changes call all video subdevices and when audio mode setup interacts with TV audio helpers.
- Core lifetime integrates multiple PCI functions for the same physical board by matching PCI bus and slot.

## Risks

- RISC DMA program generation is sensitive to scatterlist sizes, field offsets, padding, and jump placement. Off-by-one or alignment errors can corrupt capture buffers.
- `cx88_set_tvnorm()` refuses changes while queues are busy; callers that do not propagate `-EBUSY` correctly can leave userspace with stale format assumptions.
- PLL and video-standard calculations use integer arithmetic and hardware-specific constants. Small changes can break color decoding or timing for one norm.
- Shared audio DMA registers are used by both core audio support and ALSA. The downstream RISC-active guard is important to avoid clobbering ALSA capture.
- Core reference management also releases PCI memory regions. Mismatched get/put calls across mini-drivers can cause leaks or premature unmapping.

## Test/Build Signals

- Build signal: `cx88xx` compilation validates exported core helpers and shared structure assumptions.
- Runtime signal: device reset logs, successful V4L2 node initialization, TV norm changes, and stable capture indicate register programming is coherent.
- DMA signal: successful streaming with monotonically increasing vb2 sequence numbers exercises `cx88_wakeup()` and RISC/SRAM setup.
- Diagnostic signal: SRAM channel dumps and IRQ bit prints help identify DMA controller, FIFO, and interrupt-mask issues.
- Regression signal: running analog capture, ALSA capture, DVB transport, and Blackbird streaming on shared hardware stresses the exported core contracts.
