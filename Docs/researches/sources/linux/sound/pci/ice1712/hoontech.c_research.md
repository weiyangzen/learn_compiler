# Research: sources/linux/sound/pci/ice1712/hoontech.c

## Purpose
`hoontech.c` implements board support for Hoontech/STAudio/Event ICE1712 variants: SoundTrack DSP24, DSP24 Value, DSP24 Media 7.1, Event EZ8, and STAudio ADCIII. The file is mostly GPIO-latch control for external boxes, with a smaller AK4524 path for modified DSP24 Value hardware.

## Important APIs/Data Structures
- `struct hoontech_spec` stores four GPIO latch bytes (`boxbits`), a global config mask, and per-box routing/config masks.
- GPIO helpers (`snd_ice1712_stdsp24_*`) toggle latch bits for rear DAC, mute, input select, per-box channel enable, MIDI routing, and MIDI2 activation.
- `hoontech_init` is the shared initializer for regular Hoontech and STAudio behavior, parameterized by a `staudio` boolean.
- `snd_ice1712_value_init` creates a two-in/two-out AK4524 codec configuration for modified DSP24 Value hardware and immediately builds AKM controls.
- `snd_ice1712_ez8_init` applies EEPROM GPIO mask, direction, and state directly.
- `snd_ice1712_hoontech_cards[]` is the exported card-info table.

## Control Flow
Regular Hoontech/STAudio initialization sets total ADC/DAC counts to eight, allocates `hoontech_spec`, initializes all four box latch bytes with address and default signal bits, chooses global config defaults, prepares per-box channel/MIDI masks, and then writes the configured hardware state through GPIO pulses. The `staudio` mode applies the same active box configuration to all four boxes; the standard path enables all functions on the first box and leaves remaining box configs empty.

DSP24 Value initialization bypasses external box setup, allocates `ice->akm`, initializes an AK4524 template using modified-hardware GPIO masks, and creates AKM mixer controls. EZ8 initialization is the lightest path, applying EEPROM GPIO setup and leaving the rest to the core.

## Dependencies
- Depends on `ice1712.h` for GPIO register access, AKM initialization, control creation, and common device state.
- Depends on `hoontech.h` for subvendor IDs and bit-manipulation macros over `boxbits`.
- Uses kernel delays (`udelay`, `mdelay`) for latch timing and `gpio_mutex` to serialize GPIO sequences.

## Integration Points
- Exported `snd_ice1712_hoontech_cards[]` is referenced by `ice1712.c` in the probe card table.
- Regular card entries provide only `chip_init`, relying on core controls and PCM setup rather than a card-specific `build_controls` callback.
- DSP24 Value calls `snd_ice1712_akm4xxx_build_controls` inside its init callback, unlike Delta/EWS files that defer AKM controls to `build_controls`.
- MIDI names and dummy subvendor IDs in the card table let the core MPU401 creation path expose board-specific MIDI ports and model overrides.

## Risks
- GPIO latch programming depends on precise byte state in `boxbits`; a missed update can affect later writes because each latch byte is persistent state.
- Comments note historical problems and non-obvious MIDI/input crossing on ADAC2000 boxes, so the default box configuration is intentionally conservative.
- DSP24 and STAudio ADCIII can share the same real SSID; dummy IDs and explicit model selection are part of identification and can be broken by model matching changes.
- `snd_ice1712_value_init` builds AKM controls during chip init; ordering differs from other board files and could duplicate controls if later refactored carelessly.

## Test/Build Signals
- Build signal is successful compilation with AKM helper support and Hoontech GPIO macros.
- Probe signals include expected card names/model strings and MIDI port names for DSP24-class cards.
- Runtime signals for regular cards are GPIO latch writes without probe errors and functional mute/input/MIDI routing defaults.
- Runtime signals for DSP24 Value include two-channel AK4524 mixer controls and successful codec initialization.
