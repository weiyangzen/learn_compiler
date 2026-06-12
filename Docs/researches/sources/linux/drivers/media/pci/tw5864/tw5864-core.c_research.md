# Research: sources/linux/drivers/media/pci/tw5864/tw5864-core.c

## Purpose
`tw5864-core.c` is the PCI and interrupt core for Techwell TW5864 V4L2 capture/encoding boards. It registers the PCI driver, maps MMIO, initializes the V4L2 device and video subsystem, and dispatches timer and H.264 completion interrupts.

## Important APIs/data structures
The central state is `struct tw5864_dev`, especially `mmio`, `irqmask`, `h264_buf[]`, `encoder_busy`, and `next_input`. Key functions are `tw5864_initdev()`, `tw5864_finidev()`, `tw5864_isr()`, `tw5864_h264_isr()`, `tw5864_timer_isr()`, `tw5864_irqmask_apply()`, and `tw5864_interrupts_disable()`. The PCI table matches Techwell vendor/device ID `0x5864`, and `video_nr[]` lets users request `/dev/videoX` numbers.

## Control flow
Probe allocates device state, registers a V4L2 device, enables PCI, sets bus mastering and a 32-bit DMA mask, maps BAR 0, prints hardware/H.264 core versions, calls `tw5864_video_init()`, and requests a shared IRQ. The ISR reads low/high interrupt status, clears both status registers, dispatches VLC completion to `tw5864_h264_isr()` and timer events to `tw5864_timer_isr()`. The timer ISR round-robins enabled inputs looking for a new raw frame pointer, marks the encoder busy, and calls `tw5864_request_encoded_frame()`. The H.264 ISR records DMA output metadata into the next ring slot, queues bottom-half work, advances per-input GOP counters, points hardware at the next output buffers, and acknowledges the DSP/PCI interrupt.

## Dependencies
This file depends on Linux PCI, DMA mask, IRQ, V4L2 device registration, workqueues, jiffies, and register definitions in `tw5864-reg.h`. It calls video-layer functions from `tw5864-video.c`.

## Integration points
`tw5864_video_init()` allocates capture buffers and video devices that the core interrupt path fills. The ISR cooperates with `tw5864_handle_frame_work()` via `dev->h264_buf_r_index/w_index` and `dev->bh_work`. The PCI driver is registered by `module_pci_driver()`.

## Risks
Only one hardware encoder is modeled, so `encoder_busy` and round-robin scheduling must remain correct under interrupts. Ring-buffer overflow drops frames. Interrupt status handling requires extra acknowledgements for timer and VLC events. The driver comment documents known P-frame quality issues, so changing GOP or encoder register setup can affect visible output quality. MMIO register access macros assume a local variable named `dev`.

## Test/build signals
Build signals are successful compilation with `CONFIG_VIDEO_TW5864`. Runtime signals include probe logs with hardware and H.264 core versions, registered video devices, functioning timer/VLC interrupts, no repeated unknown-interrupt logs, and clean removal after disabling interrupts and unregistering V4L2.
