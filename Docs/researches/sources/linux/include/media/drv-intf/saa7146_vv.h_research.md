# Research: sources/linux/include/media/drv-intf/saa7146_vv.h

## Purpose
This header defines SAA7146 video/VBI support on top of the core SAA7146 interface. It provides capture buffer, DMA queue, video/VBI state, extension hooks, resource flags, pixel-format constants, and helper declarations.

## Important APIs/Data Structures
- `WRITE_RPS0()` and `WRITE_RPS1()` append little-endian RPS commands to device RPS memory.
- `struct saa7146_video_dma` maps the register set needed for one video DMA channel.
- `struct saa7146_format` and `struct saa7146_standard` describe pixel formats and video standards.
- `struct saa7146_buf` embeds a VB2 V4L2 buffer, list entry, activation callback, and three page tables.
- `struct saa7146_dmaqueue` tracks current buffer, queued buffers, timeout timer, and VB2 queue.
- `struct saa7146_vv` stores video and VBI queues/formats, timeout/wait state, current standard, flips, HPS source/sync, sequence number, and resource bits.
- `struct saa7146_ext_vv` lets extensions override ioctl ops, provide standards, callbacks, flags, and optional VBI write behavior.
- Declared helpers register devices, queue/finish buffers, initialize/release VV support, set capture/DMA/HPS/GPIO, and manage resources.

## Control Flow
An extension initializes VV support, registers video or VBI devices, and configures formats/standards. VB2 queue operations add `saa7146_buf` instances to DMA queues; buffer activation builds hardware state and page tables; IRQ or timeout paths finish the current buffer and advance to the next. Resource bits arbitrate DMA/HPS/clipping blocks between video and VBI users.

## Dependencies
The header includes V4L2 common/ioctl/filehandle headers, `saa7146.h`, and `videobuf2-dma-sg.h`. It depends on the core SAA7146 device and page-table structures.

## Integration Points
It is used by SAA7146 board extensions that expose analog video capture or VBI devices. It connects the SAA7146 MMIO/DMA core to V4L2 file operations and VB2 streaming queues.

## Risks
DMA queue timeout handling must avoid use-after-free during device removal. Pixel format constants encode hardware-specific packed fields, so wrong flags or swaps corrupt output. Resource arbitration must prevent simultaneous incompatible DMA/HPS use. RPS write macros assume local `dev` and `count` variables, making misuse easy.

## Test/Build Signals
Tests should stream video and VBI, queue multiple buffers, force timeout paths, switch standards/formats, test resource contention, and validate planar/composed output formats. Build checks should include both core and extension drivers using overridden ioctl ops.
