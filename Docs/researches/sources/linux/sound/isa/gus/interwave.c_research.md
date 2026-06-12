# Research: sources/linux/sound/isa/gus/interwave.c

## Purpose

`interwave.c` is the ALSA ISA/ISA-PnP driver for AMD InterWave and compatible GF1-derived cards. It combines enhanced GF1 synth support with a WSS codec, optional ROM/RAM detection, optional MIDI UART, optional effects, and, when compiled with `SNDRV_STB`, STB TEA6330T tone-control support.

## Important APIs/Data Structures

- `struct snd_interwave` stores the ALSA card, GF1 state, WSS codec, shared IRQ/status ports, optional STB I2C state, and optional PnP devices.
- PnP IDs match Gravis UltraSound PnP, STB/Dynasonic/Panasonic-style devices, and STB tone-control variants.
- Detection helpers include `snd_interwave_detect()`, `snd_interwave_detect_stb()`, `snd_interwave_detect_memory()`, and `snd_interwave_find_memory_config()`.
- Runtime setup helpers include `snd_interwave_init()`, `snd_interwave_mixer()`, `snd_interwave_probe_gus()`, and `snd_interwave_probe()`.
- Shared interrupt and PM helpers include `snd_interwave_interrupt()`, `snd_interwave_card_suspend()`, `snd_interwave_card_resume()`, and ISA/PnP wrappers.
- `struct rom_hdr` describes the InterWave ROM header used to validate ROM banks.

## Control Flow

Module parameters define card identity, ISA/PnP mode, GF1 port, optional STB tone-control port, IRQ, DMA channels, joystick DAC, MIDI enable, PCM channels, and effects. ISA probing auto-selects IRQ/DMA and optionally scans legacy ports before creating GF1 state. PnP probing activates the PnP card devices, reads assigned ports/IRQ/DMA resources, then creates the same GF1 state.

`snd_interwave_probe()` resets and verifies the InterWave revision register behavior, optionally detects the STB TEA6330T I2C bus, records GF1 and codec status ports, initializes InterWave-specific GF1 compatibility registers and flags, detects RAM/ROM layout, initializes shared GUS services, requests a shared IRQ, creates the WSS codec at `gf1.port + 0x10c`, creates WSS PCM/timer/mixer, optionally creates GF1 synth PCM, adjusts mixer controls, creates rawmidi, sets card names, and registers the ALSA card.

The shared interrupt handler checks GF1 and WSS status registers in a bounded loop and dispatches to `snd_gus_interrupt()` or `snd_wss_interrupt()`. Resume restores shared GUS state, InterWave registers, memory layout, WSS codec state, and STB TEA6330T mixer state when present.

## Dependencies

- Uses shared GUS library APIs plus ALSA WSS codec APIs.
- Uses ISA and optional PnP card infrastructure.
- STB builds depend on ALSA I2C bit operations and TEA6330T helper APIs.
- Uses legacy IRQ/DMA discovery and direct I/O register programming.

## Integration Points

- Normal builds register ISA driver `snd_interwave` and PnP driver `interwave`; STB wrapper builds register STB-specific names.
- The driver shares IRQ and DMA resources between GF1 and WSS through WSS share flags and a combined interrupt handler.
- GF1 memory and ROM information feeds the shared memory allocator and proc memory exports.
- Mixer setup extends WSS controls and renames AUX controls to Synth/CD; STB mode additionally integrates TEA6330T mixer controls.

## Risks

- ISA auto-port probing appears to return success immediately after creating GF1 state in the auto-port loop, before the common probe call in the non-auto path; this control flow should be reviewed before functional changes.
- Memory detection writes to RAM, changes enhanced/global memory configuration, and scans ROM signatures; mistakes can corrupt detected bank layout or hide ROM.
- Shared IRQ handling must drain both GF1 and WSS sources without looping forever.
- PnP setup validates fixed port relationships; relaxing those checks could create invalid register mappings.
- STB code is compiled only through `interwave-stb.c`, so normal builds do not cover TEA6330T paths.

## Test/Build Signals

- Build both `CONFIG_SND_INTERWAVE` and `CONFIG_SND_INTERWAVE_STB`, with and without `CONFIG_PNP` and `CONFIG_PM`.
- Probe should report InterWave revision, RAM/ROM layout, WSS codec, GF1 synth PCM when enabled, and optional rawmidi.
- Runtime should test WSS PCM, GF1 synth PCM, shared interrupt handling, mixer control renames, MIDI UART enablement, and suspend/resume.
- STB testing should verify tone-control port acquisition, TEA6330T mixer creation, and mixer-state restore.
