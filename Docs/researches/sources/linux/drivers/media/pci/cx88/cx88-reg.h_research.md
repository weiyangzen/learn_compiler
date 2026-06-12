# Research: sources/linux/drivers/media/pci/cx88/cx88-reg.h

## Purpose
`cx88-reg.h` is the register and bit-definition map for the cx2388x/cx88 hardware family. It supplies numeric offsets for PCI, DMA, video, audio, transport stream, GPIO/I2C, host, RISC, interrupt, and color/audio mode programming used throughout the cx88 driver.

## Important APIs/Data Structures
- The file is macro-only and guarded by `_CX88_REG_H_`.
- PCI IDs and config offsets define Conexant vendor/device values and function control registers.
- `MO_*`, `AUD_*`, `TS_*`, and related offsets identify memory-mapped registers.
- `RISC_*` constants encode the cx88 RISC DMA instruction words.
- `PCI_INT_*`, `AUD_INT_*`, `EN_*`, `SEL_*`, video input, video format, color format, DMA channel, and counter-control constants define register bitfields.

## Control Flow
There is no executable control flow. Driver control flow depends on these constants when programming hardware registers through `cx_read()`, `cx_write()`, `cx_set()`, `cx_clear()`, and `cx_andor()` from `cx88.h`.

## Dependencies
This header has minimal direct dependencies and is included by `cx88.h`. Its correctness depends on the cx2388x hardware specification and on consistent use by core, video, VBI, audio, MPEG, I2C, and input files.

## Integration Points
All files in this work item use these constants indirectly or directly: video/VBI use capture, DMA, RISC, color, and interrupt bits; MPEG uses TS and RISC bits; audio uses `AUD_*` and `EN_*`; I2C and GPIO-IR use `MO_I2C`/`MO_GP*_IO`; shared IRQ handling uses `PCI_INT_*`.

## Risks
Incorrect offsets or bit masks can cause hardware hangs, wrong DMA targets, broken interrupt acknowledgement, or audio/video misconfiguration. Because most macros are untyped integers, compile-time checking is limited. Some values are shared across multiple subsystems, so local-looking changes can alter unrelated video, audio, DVB, or IR behavior.

## Test/Build Signals
Build failures typically appear as missing macro references in cx88 objects. Runtime validation is broad hardware smoke testing: PCI probe, video capture, VBI capture, audio mode switching, IR sampling, I2C devices, and MPEG TS streaming. Register debug support under `CONFIG_VIDEO_ADV_DEBUG` can help confirm read/write behavior against these offsets.
