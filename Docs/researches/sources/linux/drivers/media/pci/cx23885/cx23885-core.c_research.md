# Research: sources/linux/drivers/media/pci/cx23885/cx23885-core.c

## Purpose

This file is the PCI/core driver for Conexant CX23885/CX23887/CX23888 PCIe media bridges. It owns module parameters, PCI probe/remove, bridge reset/shutdown, SRAM channel programming, RISC DMA program construction, MPEG transport-stream DMA queueing, interrupt fan-out, GPIO helpers, power-management hooks, and registration of the analog, DVB, MPEG encoder, IR, I2C, and audio sub-pieces.

## Important APIs/Data Structures

- `cx23885_pci_driver`, `cx23885_initdev()`, and `cx23885_finidev()` are the PCI lifecycle entry points for device discovery and teardown.
- `struct cx23885_dev`, `struct cx23885_tsport`, `struct cx23885_buffer`, `struct cx23885_riscmem`, `struct cx23885_dmaqueue`, and `struct sram_channel` are the central state and DMA structures consumed by most other files in this group.
- `cx23885_sram_channel_setup()`, `cx23885_risc_buffer()`, `cx23885_risc_databuffer()`, and `cx23885_risc_vbibuffer()` build the SRAM/CDT/RISC programs used by video, VBI, DVB, MPEG, and audio paths.
- `cx23885_start_dma()`, `cx23885_buf_prepare()`, `cx23885_buf_queue()`, `cx23885_cancel_buffers()`, and `cx23885_free_buffer()` are the shared MPEG transport-stream vb2 helpers used by DVB and encoder-like flows.
- `cx23885_irq_add_enable()`, `cx23885_irq_enable()`, `cx23885_irq_disable()`, and `cx23885_irq_remove()` manage the cached PCI interrupt mask under `pci_irqmask_lock`.
- `cx23885_gpio_set()`, `cx23885_gpio_clear()`, `cx23885_gpio_get()`, and `cx23885_gpio_enable()` abstract board GPIOs across bridge GPIO, MC417 host-bus GPIO, and unsupported high GPIO ranges.

## Control Flow

- Module load calls `cx23885_init()`, which registers `cx23885_pci_driver`; probe enters `cx23885_initdev()`, allocates `cx23885_dev`, registers the V4L2 device, enables PCI, and delegates hardware discovery to `cx23885_dev_setup()`.
- `cx23885_dev_setup()` selects bridge type and SRAM layout, resolves board ID from module parameters or subsystem IDs, initializes I2C bus register mappings and TS ports, maps BAR0, applies PCI quirks, resets hardware, registers I2C buses, calls card setup, initializes IR, and registers analog video, DVB, or cx23417 encoder functions depending on port declarations.
- Transport streaming starts when the DVB vb2 path queues buffers and calls `cx23885_start_dma()`. That routine stops the port DMA, writes SRAM channel metadata, programs TS length/SOP/generator/clock registers, adjusts pad direction for DVB versus encoder use, enables interrupts, enables the RISC controller, and optionally gates the AV clock.
- RISC buffer queueing uses a self-looping first buffer and atomically patches the previous buffer's final jump when a new buffer is appended. RISCI1 interrupts then call `cx23885_wakeup()` to complete buffers in sequence-count order.
- The top-level IRQ handler reads PCI, video A, audio, and TS port interrupt status, dispatches CI GPIO interrupts, DVB/encoder TS interrupts, video/VBI interrupts, ALSA audio interrupts, IR subdevice ISRs, and AV-core work scheduling, then clears handled PCI status.
- Remove and suspend paths stop the bridge, disable IRQs/DMA, unregister child devices, release I2C adapters, unmap MMIO, free V4L2 controls, and free `cx23885_dev`.

## Dependencies

- Linux PCI, IRQ, DMA, firmware/module, delay, spinlock, mutex, workqueue, and power-management APIs.
- Media core dependencies: V4L2 device/subdevice, videobuf2 DMA-SG, DVB helpers, rc-core, tuner/eeprom helpers, and cx2341x interfaces declared through `cx23885.h`.
- Hardware register definitions and RISC opcodes from `cx23885-reg.h`.
- Board metadata and setup hooks from the sibling card support code declared in `cx23885.h`, including `cx23885_boards`, `cx23885_subids`, `cx23885_card_setup()`, and `cx23885_gpio_setup()`.
- Other cx23885 components in this work item: I2C registration, DVB registration, video registration, IR notification/input work, and VBI/video interrupt handling.

## Integration Points

- Registers three hardware functions per board: analog V4L2 video on port A, DVB or MPEG encoder on ports B/C, and IR input when an IR subdevice exists.
- Supplies shared DMA/RISC and GPIO services to `cx23885-dvb.c`, `cx23885-video.c`, `cx23885-vbi.c`, `cx23885-f300.c`, and external cx23885 audio/encoder/card files.
- Uses `v4l2_dev.notify` to turn subdevice IR notifications into deferred work and uses `call_all()`/`call_hw()` for V4L2 subdevice coordination.
- Maps PCI interrupt bits to specialized handlers: TS packets to DVB/encoder queues, VID_A to video/VBI queues, audio to ALSA, IR to the IR subdevice, and AV core to `cx23885_av_work_handler()`.
- Exposes bridge and MC417 GPIO access for board-specific LNB voltage, tuner selection, CI, and microcontroller protocols.

## Risks

- DMA queueing relies on atomic updates to coherent RISC jump slots and matching spinlock use; incorrect ordering can lose interrupts, complete the wrong buffer, or DMA into freed memory.
- `cx23885_stop_dma()` and the DMA-reset workaround depend on `TC_REQ`/`TC_REQ_SET` behavior on specific chipsets; changing timing can reintroduce RISC opcode errors or stalls.
- The interrupt handler reads several status/mask registers and dispatches based on board port types; a bad board table entry can route an interrupt to the wrong subsystem.
- GPIO helpers warn but still touch MC417 registers when encoder ports are present, so board-specific GPIO changes can conflict with cx23417 host-bus pins.
- Probe failure paths cross many partially initialized subsystems; missing an unregister or module put can leak I2C clients, IRQs, MMIO mappings, or V4L2 state.

## Test/Build Signals

- Build signal: this file must compile with the media PCI driver and export all prototypes declared in `cx23885.h`.
- Probe signal: kernel logs should show `cx23885 driver version`, bridge/board identification, PCI resource mapping, hardware revision, and registered child devices for the detected board.
- Streaming signal: DVB/video capture should complete buffers with increasing vb2 sequence numbers and no `mpeg risc op code error`, `video risc op code error`, FIFO overflow, or DMA-stall messages.
- Interrupt signal: `debug` and `irq_debug` module parameters should reveal PCI and port masks matching the active function.
- Suspend/resume signal: `cx23885_shutdown()` followed by `cx23885_reset()` should leave registered devices usable after resume.
