# Research: sources/linux/drivers/media/platform/allegro-dvt/allegro-core.c

## Purpose
This is the main Allegro DVT V4L2 memory-to-memory encoder driver. It probes the platform device, loads Allegro firmware, initializes the MCU mailbox protocol, exposes `/dev/video*`, manages V4L2 controls/formats/queues, creates firmware channels, submits NV12 frames, and completes H.264 or HEVC encoded output.

## Important APIs/Data Structures
Central structures are `allegro_dev`, `allegro_channel`, `allegro_mbox`, `allegro_buffer`, `allegro_encoder_buffer`, `allegro_m2m_buffer`, and `fw_info`. Important operation tables are `allegro_queue_ops`, `allegro_ctrl_ops`, `allegro_ioctl_ops`, `allegro_fops`, `allegro_m2m_ops`, `allegro_pm_ops`, and the `platform_driver`. Important functions include `allegro_probe()`, `allegro_fw_callback()`, `allegro_mcu_hw_init()`, `allegro_create_channel()`, `allegro_device_run()`, `allegro_channel_finish_frame()`, and `allegro_irq_thread()`.

## Control Flow
Probe maps `regs` and `sram`, creates regmaps, gets clocks and IRQ, registers a V4L2 device, then requests firmware asynchronously. The firmware callback validates firmware sizes, enables runtime PM, resets the MCU, copies MCU and codec firmware, initializes mailboxes, waits for init handshakes, initializes the V4L2 mem2mem device, and registers a video node. Users open a channel, configure controls and formats, queue output/capture buffers, and stream on capture to create the MCU channel. `device_run` removes one source and one destination buffer, sends a stream-buffer command and an encode-frame command, and finishes the mem2mem job. IRQ thread drains status mailbox messages and dispatches init, create-channel, destroy-channel, and encode-frame responses. Encode completion validates firmware partition metadata, prepends SPS/PPS or VPS/SPS/PPS for IDR/I frames, writes filler when needed, sets payload/flags, and completes vb2 buffers.

## Dependencies
This file depends on platform devices, firmware loading, runtime PM, clocks, IRQs, regmap MMIO/SRAM, syscon settings, DMA coherent allocation, V4L2 device/file/ioctl/control/event APIs, V4L2 mem2mem, vb2 DMA-contig, and local Allegro mailbox/NAL helpers. It also depends on firmware files `al5e_b.fw` and `al5e.fw` and compatible string `allegro,al5e-1.1`.

## Integration Points
The Kconfig/Makefile build this file into `allegro.o`. It integrates with `allegro-mail.c` for firmware command encoding/decoding and with `nal-h264.c`/`nal-hevc.c` for generated parameter sets. Device tree provides resources, clocks, IRQ, and syscon settings; userspace interacts through V4L2 mem2mem ioctls and controls.

## Risks
Firmware ABI assumptions are high risk: supported firmware is identified by file size, mailbox layouts are version-sensitive, and channel creation waits synchronously for MCU responses. Buffer safety depends on firmware partition offsets and sizes being validated before writing parameter sets. Shadow-list pointer handles must match exactly or buffers are completed with errors. Runtime PM and async firmware paths must deinitialize only initialized resources. Format changes update control ranges, so stale controls during active channels are prevented by grabbing controls.

## Test/Build Signals
Build signals include successful `CONFIG_VIDEO_ALLEGRO_DVT` compilation and linking with mailbox/NAL objects. Runtime signals include firmware version log, successful `/dev/video*` registration, `INIT` completion, channel creation with internal/reference buffers, successful streamon on capture/output queues, valid H.264/HEVC encoded frames, EOS events on drain, and no mailbox timeout or partition-table bounds errors.
