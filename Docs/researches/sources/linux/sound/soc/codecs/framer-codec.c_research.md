# Research: sources/linux/sound/soc/codecs/framer-codec.c

## Purpose
Implements an ASoC codec wrapper around the Linux framer subsystem. It exposes a 32-slot, 8 kHz DSP-B audio interface and converts framer carrier status into ALSA jack events for line-in/line-out presence.

## Important APIs/Data Structures
`struct framer_codec` stores the framer handle, device, jack object, notifier, carrier work item, and max playback/capture slot counts. The DAI driver named `framer` supports playback and capture up to `FRAMER_NB_CHANNEL` channels at 8 kHz with formats refined at startup. `framer_dai_ops` provides `startup`, `set_tdm_slot`, and auto-selectable DSP-B format. Component probe/remove manage framer lifecycle and notifier registration.

## Control Flow
Platform probe allocates state, gets the parent framer with `devm_framer_get()`, and registers the ASoC component and DAI. `set_tdm_slot` accepts default/8-bit slots, counts TX/RX mask bits, and stores max channel counts. `startup` computes the format mask and frame-bit constraint from the selected slot count, then installs paired hardware rules: channels are refined by format width, and formats are refined by channel count. Component probe creates a jack, initializes and powers on the framer, verifies status support, registers a notifier, and queues initial carrier reporting. Framer status events queue work that reads link state and reports `SND_JACK_LINEIN | SND_JACK_LINEOUT`.

## Dependencies
Depends on the framer framework, notifier/workqueue APIs, ASoC DAI/DAPM/jack helpers, PCM hardware constraint helpers, and platform-device registration.

## Integration Points
Registers platform driver `framer-codec` and DAI `framer`. Machine drivers configure TDM masks and connect playback/capture routes. The framer provider supplies carrier status and events through `framer_get_status()` and `framer_notifier_register()`.

## Risks
If `set_tdm_slot` is not called, both max channel counts stay zero and startup yields no formats. Only 8-bit slot width is supported. The channel/format rules assume physical sample widths divide the available 8-bit time slots cleanly, so uncommon PCM formats are rejected.

## Test/Build Signals
Build should validate framer headers, ASoC registration, and notifier usage. Runtime signals include successful framer init/power-on, jack creation, carrier jack reports on status events, and PCM negotiation that constrains channels/formats according to configured TDM masks.
