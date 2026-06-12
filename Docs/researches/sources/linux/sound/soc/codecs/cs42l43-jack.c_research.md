# Research: sources/linux/sound/soc/codecs/cs42l43-jack.c

## Purpose

`cs42l43-jack.c` implements CS42L43 accessory detection and jack-control behavior. It configures firmware/device-property driven debounce and bias settings, handles tip/ring sense, automatic type detection, load detection, headset bias, button detection, bias-clamp recovery, manual jack override controls, and ALSA jack reporting.

## Important APIs and Data Structures

- `cs42l43_set_jack()` configures accessory detection and stores the active `snd_soc_jack`.
- IRQ handlers include `cs42l43_bias_detect_clamp()`, `cs42l43_button_press()`, `cs42l43_button_release()`, and `cs42l43_tip_sense()`.
- Delayed work entry points include `cs42l43_bias_sense_timeout()` and `cs42l43_tip_sense_work()`.
- `cs42l43_clear_jack()` returns the hardware to a neutral jack-detection state.
- `cs42l43_jack_get()` and `cs42l43_jack_put()` implement the manual jack override mixer control, backed by `cs42l43_jack_enum`.
- Static configuration tables map supported detect times, debounce values, ramp times, bias-sense currents, button thresholds, and manual override modes.

## Control Flow

`cs42l43_set_jack()` resumes the device, locks `jack_lock`, stores the jack pointer, reads optional properties such as button ohms, detect time, bias-ramp, bias-sense current, tip/ring debounce, and ring-sense mode, then writes accessory-detect registers. A NULL jack path clears the pointer while still updating base control registers.

Tip sense IRQs cancel pending bias and tip work, compute debounce delay, and queue `tip_sense_work`. The work function resumes the device, locks `jack_lock`, reads tip/ring debounced state, and either reports removal or performs accessory classification. Insertions on SoundWire hold a runtime PM reference while the jack remains present. Optical detection can bypass full type detection when ring sense is enabled and absent.

Automatic type detection starts headset bias in type-detect mode, enables hardware detection, waits for the `type_detect` completion, reads `HS_STAT`, and dispatches to load detection for headset/headphone/lineout cases. Load detection temporarily shuts down and later restores headphone state, applies 3-pole or 4-pole register patches, waits for load completion, reads load results, and maps impedance to headphone or line-out reports. Four-pole headset classification starts normal headset bias and button detection.

Button press IRQs resume the device, validate that detection is running, wait for comb-filter settling, read DC status, reject events during removal or bias clamp, convert the status to an estimated resistance, and map it to one of six ALSA button bits using configured thresholds. Release IRQs clear all button bits if button detection is running.

Manual override control clears current jack state, applies a selected static switch/bias/clamp configuration, optionally starts bias/button detection or wide-swing line-in handling, and reports the selected jack type. Selecting `None` requeues automatic tip-sense work.

## Dependencies

This file depends on `struct cs42l43_codec` from `cs42l43.h`, CS42L43 core regmap and register definitions, Linux PM runtime, completions, delayed work, mutexes, ASoC component/control helpers, DAPM locking for load detect, and ALSA jack reporting.

## Integration Points

- `cs42l43.c` registers the component `.set_jack` callback, jack override control, IRQ mappings, completions, and delayed work used here.
- Hardware IRQs mapped in `cs42l43.c` call this file's handlers for tip sense, button events, bias clamp, type-detect completion, and load-detect completion.
- DAPM and playback state from `cs42l43.c` are consulted through `hp_ena`, `adc_ena`, `hp_ilimited`, and completions while load detection temporarily reconfigures audio blocks.
- SoundWire presence from `priv->core->sdw` affects runtime PM lifetime while a jack is inserted.

## Risks

- This file has many sleepable operations under `jack_lock`; lock ordering with DAPM mutexes and PM callbacks must remain consistent.
- Accessory classification depends on precise debounce, bias ramp, completion, and load-detection timings. Property validation errors or unsupported property values abort setup.
- Button resistance calculations can misclassify if configured thresholds are unordered or hardware readings occur before settling.
- Jack removal during type/load/button detection is explicitly checked; missing checks in new paths could report stale accessory state.
- Manual override bypasses automatic detection and directly manipulates switch matrices, so it must stay synchronized with hardware register definitions.

## Test and Build Signals

- Build coverage requires the CS42L43 codec platform driver and jack support declarations in `cs42l43.h`.
- Runtime tests should cover no-jack setup, headphone, CTIA/OMTP headset, line-out, optical/ring-sense path, removal during detection, button press/release, bias clamp timeout, and manual override values.
- PM tests should cover suspend debounce behavior, SoundWire inserted-jack runtime PM references, and delayed work cancellation on suspend/remove.
- Useful logs include property validation errors, jack detect failures, button resistance debug output, and load/type detect timeouts.
