# Research: sources/linux/sound/pci/ca0106/ca0106_main.c

## Purpose

`ca0106_main.c` is the core ALSA PCI driver for Creative CA0106-based cards such as Audigy LS and Live 24-bit variants. It handles module parameters, PCI probe, card-detail matching, hardware initialization, PCM playback/capture devices, AC97 access, I2C/SPI codec programming, MIDI integration, interrupt handling, power management, and ALSA card registration.

## Important APIs/Data Structures

- Module parameters are `index`, `id`, `enable`, and `subsystem`.
- `ca0106_chip_details` maps subsystem serials to model names and hardware flags such as AC97, GPIO routing, I2C ADC, and SPI DAC mapping.
- `snd_ca0106_playback_hw` and `snd_ca0106_capture_hw` define the ALSA PCM capabilities: S16/S32 LE formats, 48/96/192 kHz rates, two-channel streams, period limits, and buffer limits.
- `snd_ca0106_ptr_read()` and `snd_ca0106_ptr_write()` access the CA0106 indexed register file under `emu_lock`.
- `snd_ca0106_i2c_write()` and `snd_ca0106_spi_write()` program external ADC/DAC hardware and poll transaction completion.
- PCM callbacks open/close/prepare/trigger/pointer separate front, rear, center/LFE, side/unknown playback and four capture channels.
- `ca0106_init_chip()` initializes SPDIF bits, mutes, routing, capture controls, playback/capture channel registers, I2C ADC defaults, SPI DAC defaults, GPIO, and audio enable state.
- `snd_ca0106_interrupt()` handles playback/capture period interrupts, MIDI interrupts, extended interrupt ack, and global interrupt ack.
- PM callbacks `snd_ca0106_suspend()` and `snd_ca0106_resume()` stop/reinitialize the chip and coordinate AC97, mixer, and SPI restoration.

## Control Flow

Probe enters through `snd_ca0106_probe()`, which delegates to `__snd_ca0106_probe()` with ALSA cleanup on error. The inner probe allocates an ALSA card, calls `snd_ca0106_create()` to enable PCI, set a 32-bit DMA mask, request regions and IRQ, allocate the period-table DMA buffer, read subsystem IDs, choose `struct snd_ca0106_details`, and initialize the chip. It then creates four PCM devices, optionally creates an AC97 mixer, installs CA0106 mixer controls, initializes MIDI channel A, optionally creates proc diagnostics, registers the ALSA card, and stores the card as PCI driver data.

Playback open allocates per-substream `snd_ca0106_pcm`, records the logical channel, marks the channel in use, applies integer and 64-byte period constraints, powers non-front SPI DAC channels on when needed, and restores SPDIF bits. Playback prepare builds the channel's period table in the shared DMA buffer, selects rate and sample format registers, writes playback DMA/list/period/fifo registers, and programs SPDIF/DAC rate state. Playback trigger enables or disables the basic and extended interrupt bits for the channel and updates the running flag. Pointer reads the list pointer plus current playback pointer until stable.

Capture open mirrors playback setup for capture channels. Capture prepare programs capture DMA address, buffer size, format, rate, source, and pointer state. Capture trigger enables/disables capture interrupt bits and running state. Capture pointer reads `CAPTURE_POINTER` and maps it to frames.

Interrupt flow reads `CA0106_IPR`, returns `IRQ_NONE` when no status is pending, reads `EXTENDED_INT`, checks playback and capture channel masks, calls `snd_pcm_period_elapsed()` for active channel streams, acknowledges `EXTENDED_INT`, dispatches MIDI if its bits are pending, and writes the global interrupt status back to `CA0106_IPR`.

## Dependencies

This file depends on Linux PCI, DMA mapping, IRQ, delay, module, I/O, and slab facilities; ALSA core, init, PCM, AC97, and info APIs; and shared CA0106 constants/structures from `ca0106.h`. It also calls mixer/proc/MIDI functions built into the same composite driver.

## Integration Points

- Registers the `ca0106_driver` PCI driver with Creative device ID `0x0007`.
- Calls `snd_ca0106_mixer()`, `snd_ca0106_proc_init()`, and `ca_midi_init()` to integrate split driver components.
- Supplies `snd_ca0106_ptr_read/write()`, `snd_ca0106_i2c_write()`, and `snd_ca0106_spi_write()` to mixer and proc code.
- Uses `struct snd_ca0106_details` to decide whether AC97, I2C ADC, SPI DAC, and GPIO mux controls are valid.
- Uses `card->private_free`, `card->sync_irq`, devres PCI allocation, and ALSA managed card allocation to tie cleanup to card lifetime.

## Risks

The driver programs many magic register values and has comments noting unsupported rates, unstable unload behavior, and hardware-specific caveats. Playback format appears global even though streams are per-channel, so simultaneous streams with different formats can conflict. Several interrupt paths contain FIXME comments about selecting the correct substream, making channel bookkeeping important. SPI/I2C transactions return generic failures after polling and can leave external codecs partially configured. `ca0106_stop_chip()` notes uncertainty about stopping DMA transfers before freeing pages. MIDI channel B structure exists, but probe initializes only channel A in this file.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_SND_CA0106`, optional `CONFIG_PM_SLEEP`, optional AC97 support, and optional proc support through the Makefile. Runtime signals include model/serial logging, four PCM devices with playback/capture substreams, working period interrupts for each active channel, valid pointer movement under playback and capture, AC97 mixer creation only for AC97 variants, working I2C/SPI codec setup for matching variants, MIDI channel A registration, and suspend/resume restoring audio and mixer state.
