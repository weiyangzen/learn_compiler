# Research: sources/linux/sound/atmel/ac97c.c

## Purpose
`ac97c.c` is the ALSA platform driver for the Atmel AT91 AC97 Controller. It creates an ALSA card, AC97 bus/mixer, and duplex PCM device, programs controller channel assignments, uses the Atmel PDC for buffer movement, and handles AC97 channel interrupts.

## Important APIs/Data Structures
- `struct atmel_ac97c` stores clock, platform device, playback/capture substreams, ALSA card/PCM/AC97 objects, current duplex format/rate, period indices, registers, IRQ, open count, and optional reset GPIO.
- `atmel_ac97c_hw` defines PCM constraints: 16-bit LE/BE, continuous 4-48000 Hz, 1-2 channels, fixed 4096-byte periods, and joint duplex.
- `atmel_ac97_playback_ops` and `atmel_ac97_capture_ops` implement ALSA PCM callbacks.
- `atmel_ac97c_interrupt()` handles channel A end TX/RX events and codec channel events.
- `atmel_ac97c_write()` and `atmel_ac97c_read()` implement AC97 bus register access through codec output/input registers.
- `atmel_ac97c_probe()` and `atmel_ac97c_remove()` manage platform lifecycle.

## Control Flow
Probe obtains MMIO and IRQ resources, enables `ac97_clk`, allocates an ALSA card, requests the IRQ, maps registers, obtains an optional reset GPIO, resets the controller, enables codec overrun events, creates the AC97 bus and mixer, creates PCM streams, registers the card, and stores driver data.

Open increments a shared open count and constrains the second stream to the first stream's selected rate/format. Hardware params record the current rate and format. Prepare assigns AC97 left/right slots to channel A, configures 16-bit endian mode and DMA enable, enables underrun or overrun/end interrupts, sets VRA and codec sample rate, and primes current/next PDC pointers. Trigger enables or disables TX/RX PDC transfer and channel A. Interrupt handling advances period counters, programs the next PDC pointer/count, and calls `snd_pcm_period_elapsed()`.

## Dependencies
- Platform device resources, clocks, GPIO descriptors, MMIO, IRQs, and Atmel PDC register definitions.
- ALSA core, PCM, AC97 codec/bus helpers, and managed buffers.
- Register macros from `ac97c.h`.

## Integration Points
- Matches device tree compatible `atmel,at91sam9263-ac97c`.
- Exposes AC97 mixer controls through `snd_ac97_mixer()`.
- Uses `snd_ac97_pcm_assign()` with playback, PCM input, and mic input slot definitions.

## Risks
- Duplex streams share controller channel A configuration and force common rate/format.
- Period size is fixed at 4096 bytes; applications outside these constraints must be adapted by ALSA plugins.
- The interrupt handler assumes active substream pointers when ENDTX/ENDRX events fire.
- Suspend/resume only toggles the peripheral clock and does not rebuild AC97 state.

## Test/Build Signals
- Build requires `CONFIG_SND_ATMEL_AC97C` on AT91.
- Probe success logs controller address and IRQ.
- Runtime validation should cover 44.1/48 kHz playback/capture, mono/stereo slot assignment, underrun/overrun event logs, and PDC pointer wraparound.
