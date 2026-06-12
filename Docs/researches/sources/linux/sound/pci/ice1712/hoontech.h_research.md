# Research: sources/linux/sound/pci/ice1712/hoontech.h

## Purpose
`hoontech.h` defines Hoontech/STAudio/Event board IDs, the exported card table declaration, and the GPIO latch bit-manipulation macros used by `hoontech.c`.

## Important APIs/Data Structures
- `HOONTECH_DEVICE_DESC` lists SoundTrack DSP24, DSP24 Value, DSP24 Media 7.1, and Event EZ8 descriptions.
- `ICE1712_SUBDEVICE_*` constants include real and dummy IDs for Hoontech, Event, and STAudio model paths.
- `extern struct snd_ice1712_card_info snd_ice1712_hoontech_cards[];` exposes card metadata to the core probe path.
- `ICE1712_STDSP24_*` macros mutate indexed `boxbits` latch bytes to set box select, rear DAC, channel enables, MIDI routing, mute, input select, address, and clock.
- Configuration flags define global STDSP24 features and per-box channel/MIDI assignment bits.
- Modified DSP24 Value GPIO masks define AK4524 chip-select, serial data, and serial clock lines.

## Control Flow
The header has no executable logic. Its macros are state-mutating expressions used by `hoontech.c` before each GPIO latch write. Per-box and global config flags drive loops in `hoontech_init`.

## Dependencies
- Requires `struct snd_ice1712_card_info` at inclusion sites.
- Assumes a four-byte latch-state array where the address selects which external latch byte is being programmed.
- Assumes ICE1712 GPIO bit 5 is the latch clock (`ICE1712_STDSP24_CLOCK_BIT`).

## Integration Points
- Included by `hoontech.c` for all Hoontech-specific GPIO state construction.
- Included by `ice1712.c` so the core can reference `snd_ice1712_hoontech_cards[]` and special-case STDSP24 GPIO initialization.
- The modified-hardware AK4524 masks feed `snd_ice1712_akm4xxx_init` through `hoontech.c`.

## Risks
- Macros directly assign into `r[index]`, so callers must pass a mutable four-byte state object and preserve state across operations.
- Dummy IDs are intentionally used for model override paths; treating all IDs as physical EEPROM values would break DSP24 Value, EZ8, or STAudio ADCIII selection.
- Bit polarity is embedded in call sites rather than strongly typed, making channel/MIDI routing easy to invert accidentally.

## Test/Build Signals
- Compile-time signal is clean inclusion by Hoontech and core files.
- Probe-time signal is correct matching through real or dummy model IDs.
- Runtime signal is stable GPIO latch programming for STDSP24 boxes and successful AK4524 serial access on DSP24 Value hardware.
