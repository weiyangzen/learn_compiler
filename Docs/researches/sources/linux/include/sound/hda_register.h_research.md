# Research: sources/linux/include/sound/hda_register.h

## Purpose
This header is the register map for Intel High Definition Audio controllers and HDA extended capabilities. It defines controller, command ring, stream descriptor, position buffer, global time sync, processing pipe, multilink, SPIB, DRSM, and stream-format constants used by HDA bus and stream code.

## Important APIs/Data Structures
The file is macro-oriented. Important groups include global controller registers such as `AZX_REG_GCAP`, `AZX_REG_GCTL`, `AZX_REG_INTCTL`, CORB/RIRB registers, immediate command registers, stream descriptor registers such as `AZX_REG_SD_CTL`, `AZX_REG_SD_LPIB`, `AZX_REG_SD_FORMAT`, stream control/status bits, BDL helpers, capability IDs, and format construction macros like `AZX_STREAM_FORMAT_*`. It also provides register accessor macros such as `snd_hdac_chip_readb_poll`, `snd_hdac_chip_readw_poll`, and `snd_hdac_chip_readl_poll`.

## Control Flow
Controller initialization reads capability registers, resets the link, configures CORB/RIRB DMA, enables interrupts, and sets up stream descriptors. PCM paths write stream format, buffer length, BDL base, LVI, and control bits before starting or stopping streams. Extended HDA paths discover capability blocks and use PP/ML/SPIB/DRSM offsets for display, low-power, and firmware/DSP scenarios.

## Dependencies
It includes Linux MMIO helpers and `sound/hdaudio.h`. Most constants are consumed by inline accessors in `hdaudio.h` and implementation files that own actual register programming.

## Integration Points
The header binds HDA controller drivers, stream helpers, extended HDA link management, and DSP-capability code to the hardware register layout. The symbolic offsets prevent implementation files from hardcoding numeric register addresses.

## Risks
Register constants are hardware ABI; incorrect values can corrupt DMA, hang streams, or lose interrupts. Some fields overlap by controller generation, so callers must use the right capability checks. Polling helpers depend on correct delay and timeout choices in callers.

## Test/Build Signals
Build signals are compile coverage of HDA controller and extended-HDA users. Runtime signals include successful CORB/RIRB startup, stream interrupt handling, stable PCM playback/capture, correct link reset, and no register timeout warnings.
