# Research: sources/linux/sound/pcmcia/vx/vxp_ops.c

## Purpose
This file implements VXPocket low-level hardware operations for the generic Digigram VX core. It covers register I/O, FPGA/DSP firmware loading, interrupt acknowledgement, pseudo-DMA transfers, codec writes, mic controls, input source selection, clock source selection, and board reset callbacks.

## Important APIs/Data Structures
- `snd_vxpocket_ops` is the exported callback table consumed by `snd_vx_create()`.
- `vxp_reg_offset[]`, `vxp_inb()`, and `vxp_outb()` map generic VX registers to PCMCIA I/O offsets under `struct snd_vxpocket::port`.
- `vxp_load_dsp()` sequences boot image, Xilinx image, DSP boot, and DSP image loading by index.
- `vxp_dma_write()` and `vxp_dma_read()` perform 16-bit pseudo-DMA transfers into or out of ALSA runtime buffers using `struct vx_pipe::hw_ptr`.
- `vx_set_mic_level()` and `vx_set_mic_boost()` implement the hardware side of mixer controls.

## Control Flow
Firmware loading first checks the Xilinx magic byte, sends boot firmware through generic VX helpers, downloads the Xilinx bitstream byte by byte with ISR/RX handshakes, verifies the final magic word, resets codec and DSP, then loads DSP firmware stages. IRQ handling calls `vxp_test_and_ack()` to verify a MEMIRQ is pending and pulse the ACK bit. PCM transfer setup selects read or write pseudo-DMA mode, streams 16-bit words with wrap handling, and then releases DMA selection. Source selection edits cached `regCDSP` bits for digital, line, or mic input and restores mic level/boost as needed.

## Dependencies
This file depends on generic VX core helpers such as `vx_check_isr()`, `vx_wait_isr_bit()`, `vx_wait_for_rx_full()`, `snd_vx_load_boot_image()`, `snd_vx_dsp_boot()`, and `snd_vx_dsp_load()`. It also depends on Linux firmware objects, port I/O, delays, and constants from `vxpocket.h`.

## Integration Points
`vxpocket.c` passes `snd_vxpocket_ops` to `snd_vx_create()`. `vxp_mixer.c` uses the exported mic setters, and generic VX PCM/firmware/control code calls the callback table to perform device-specific work. The PCMCIA resource path must set `struct snd_vxpocket::port` before these callbacks access registers.

## Risks
Firmware load handshakes are timing-sensitive and return `-EIO` on timeout or magic failure. Pseudo-DMA assumes even byte counts and hardware-required alignment; incorrect count or buffer wrap handling can corrupt audio. Cached register fields `regCDSP` and `regDIALOG` must stay synchronized with hardware writes, especially across source changes and DMA mode transitions.

## Test/Build Signals
Build checks should resolve all generic VX callback symbols. Runtime signals include successful firmware request/load, no Xilinx mismatch or magic-word errors, working shared IRQ acknowledgement, stable playback/capture through pseudo-DMA, and correct response to source and clock control changes.
