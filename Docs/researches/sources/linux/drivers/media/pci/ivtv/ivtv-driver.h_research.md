# Research: sources/linux/drivers/media/pci/ivtv/ivtv-driver.h

## Purpose
`ivtv-driver.h` is the central internal header for the ivtv driver. It defines memory layout, stream IDs, register offsets, debug macros, option/state structs, DMA and queue structures, open-file context, YUV and VBI state, the main `struct ivtv`, helper macros for memory-mapped I/O and V4L2 subdevice calls, and core function prototypes shared across ivtv modules.

## Important APIs/Data Structures
- Memory layout macros describe encoder, decoder, and register windows in PCI BAR space.
- Stream type macros define nine encoder/decoder stream slots used throughout the driver.
- Register macros cover DMA, IRQ, SDRAM, hardware block, VPU/APU/SPU, and decoder line-field registers.
- Debug macros wrap V4L2 logging behind `ivtv_debug` bitmasks.
- `struct ivtv_options` stores per-instance module parameter results.
- `struct ivtv_mailbox`, `struct ivtv_mailbox_data`, and `struct ivtv_api_cache` support firmware mailbox command transport.
- `struct ivtv_buffer`, `struct ivtv_queue`, and `struct ivtv_stream` model stream buffers, queues, DMA state, wait queues, and V4L2 devices.
- `struct ivtv_open_id` links a V4L2 file handle to a stream type and `struct ivtv`.
- `struct yuv_playback_info` and `struct vbi_info` hold output and VBI-specific runtime state.
- `struct ivtv` aggregates PCI, V4L2, controls, subdevices, locks, stream state, IRQ/DMA state, I2C state, firmware mailbox state, VBI/YUV/OSD state, and extension hooks.
- Inline and macro APIs include `to_ivtv()`, `file2id()`, `ivtv_raw_vbi()`, `read_reg()`, `write_reg_sync()`, `read_enc()`, `write_dec_sync()`, `ivtv_call_hw()`, and error-propagating subdevice call variants.

## Control Flow
The header has no standalone runtime flow, but it controls almost every code path through shared flags and structs. Probe initializes `struct ivtv`; fileops mutates `ivtv_stream` queues and flags; firmware code uses mailbox and MMIO macros; I2C and GPIO register subdevices against `v4l2_dev`; IRQ and DMA code use stream and global flags to schedule work; controls and routing read/write standard, input, audio, VBI, and YUV fields.

## Dependencies
It includes Linux kernel headers for modules, PCI, interrupts, locks, I2C, DMA/scatterlists, threads, timers, mutexes, userspace access, and endian helpers. It includes media framework headers for V4L2 ioctl/control/device/file-handle APIs, tuners, cx2341x, and IR I2C support. It also includes the public `linux/ivtv.h` uAPI. `struct ivtv_card` is forward-declared for the card database.

## Integration Points
- All listed implementation files include this header either directly or through their own headers.
- `ivtv-cards.h` supplies the concrete `struct ivtv_card` content stored in `struct ivtv`.
- Stream, firmware, ioctl, routing, IRQ, UDMA, VBI, YUV, GPIO, I2C, ALSA, and framebuffer paths share this state layout.
- Exported functions declared here are implemented in `ivtv-driver.c` and consumed internally or by companion modules.

## Risks
This header is a high-blast-radius file. Any field layout or flag semantic change can break multiple modules. Several bit numbers are shared through atomic bit operations, so reuse or renumbering can cause subtle races. MMIO macros assume a local variable named `itv` and correct mapped memory pointers. `struct ivtv` combines many subsystems, so initialization order and lifetime discipline are critical. Stream IDs are array indices and public internal constants, so reordering requires broad updates.

## Test/Build Signals
Compilation of the full ivtv driver is the primary structural test because most files depend on this header. Runtime signals include stable probe/open/stream/IRQ behavior, correct debug logging, safe DMA and waitqueue operation, and correct V4L2 subdevice dispatch. Static analysis should pay special attention to bit flag collisions, lock ordering, pointer lifetime, and MMIO access assumptions.
