# Research: sources/linux/sound/soc/codecs/da7219-aad.c

## Purpose

`da7219-aad.c` implements the DA7219 accessory detection companion block for the main DA7219 ASoC codec driver. It handles jack insertion/removal, headset versus line/headphone classification, four-button headset reporting, firmware/platform AAD configuration, IRQ setup, suspend/resume behavior, and allocation of the private AAD state used by `da7219.c`.

## Important APIs and Data Structures

- `da7219_aad_jack_det()` is the component `.set_jack` backend; it records the active `struct snd_soc_jack`, emits an initial empty report, and enables/disables `DA7219_ACCDET_EN_MASK`.
- `struct da7219_aad_priv` is allocated in `da7219_aad_probe()` and stores the component, IRQ, button/micbias settings, ground-switch timing, workqueue, work items, jack pointer, and resume/removal state.
- `da7219_aad_irq_thread()` is the threaded IRQ handler for AAD event registers `DA7219_ACCDET_IRQ_EVENT_A/B`.
- `da7219_aad_btn_det_work`, `da7219_aad_hptest_work`, and `da7219_aad_jack_det_work` defer slow micbias, headphone impedance, and ground-switch operations outside the interrupt thread.
- Firmware conversion helpers map device properties such as `dlg,btn-cfg`, `dlg,mic-det-thr`, and `dlg,jack-det-rate` into `enum da7219_aad_*` values from `<sound/da7219-aad.h>`.
- `da7219_aad_init()` and `da7219_aad_exit()` own workqueue creation, IRQ request/free, and AAD IRQ mask programming.

## Control Flow

Probe-time setup starts in `da7219_aad_probe()`, which allocates AAD private data, attaches it to `da7219->aad`, and fills `da7219->pdata->aad_pdata` from the firmware child node `da7219_aad` when platform data is absent. Later, main codec component probe calls `da7219_aad_init()`: it stores the component pointer, applies AAD platform data to registers, disables button detection, computes ground-switch timing from the jack-detect rate, creates a single-thread workqueue, initializes work items, requests a low-triggered threaded IRQ, and unmasks AAD events.

Runtime jack detection is enabled by `da7219_aad_jack_det()`. The IRQ thread bulk-reads event registers, reads `DA7219_ACCDET_STATUS_A`, schedules delayed ground-switch enable on insertion, clears latched events by writing them back, and then branches on insertion status. Insert events report `SND_JACK_MECHANICAL`; detect-complete events cancel ground-switch work, disable the ground switch, then either report a 4-pole headset and schedule button setup or schedule the headphone/lineout impedance test for non-headset plugs. Button events are translated to `SND_JACK_BTN_0` through `SND_JACK_BTN_3` using the event-B bit order. Removal cancels all pending work, undrives headphone outputs, disables button detection, drops micbias through DAPM, clears `micbias_on_event`, disables the ground switch, and reports the all-zero state.

Button detection work enables headphone output drivers, force-enables the `Mic Bias` DAPM pin, polls `MICBIAS_UP_STS`, optionally applies a higher micbias pulse, and finally writes the configured button debounce field. Headphone test work locks DAPM, control, and PLL state; optionally enables MCLK and PLL; bypasses regcache while saving current settings; forces a tone-generator-driven output path; reads the HP test comparator; restores cached registers region by region; and reports either `SND_JACK_HEADPHONE` or `SND_JACK_LINEOUT` only if the jack is still inserted.

Suspend disables the AAD IRQ and jack detection, cancels pending ground-switch work, disables the ground switch, and records whether micbias needs restoration. Resume restores micbias for an inserted headset, re-enables accessory detection, and enables the IRQ.

## Dependencies

- Main DA7219 private state, register map, PLL helper, locks, MCLK, and `micbias_on_event` from `da7219.h` and `da7219.c`.
- AAD register addresses, bit masks, and local private structure definitions from `da7219-aad.h`.
- Public platform-data enums from `<sound/da7219-aad.h>` and `<sound/da7219.h>`.
- Linux I2C, firmware property, workqueue, clock, regmap, IRQ, PM wake IRQ, DAPM, and jack-reporting APIs.

## Integration Points

- Called by `da7219_i2c_probe()` through `da7219_aad_probe()` and by main component probe/remove through `da7219_aad_init()` and `da7219_aad_exit()`.
- Exposed to the main codec driver through `da7219_aad_jack_det()`, `da7219_aad_suspend()`, and `da7219_aad_resume()`.
- Consumes the firmware child node named `da7219_aad`; the parent DA7219 firmware parser creates the top-level platform data.
- Reports ALSA jack state through `snd_soc_jack_report()` using `DA7219_AAD_REPORT_ALL_MASK`.
- Coordinates with the DAPM pin named `Mic Bias` and the main codec DAPM event that delays the first mic PGA power-up after micbias is enabled.

## Risks

- `da7219_aad_init()` returns immediately on `request_threaded_irq()` failure without destroying the already created workqueue, so the failure path relies on probe teardown context rather than a local cleanup.
- The ground-switch register accesses use literal registers `0xFB`, `0xF0`, and `0x75`; these are not self-describing and are outside the named AAD register set.
- The insertion delay is computed as `gnd_switch_delay * multiplier - 2`; very small future debounce values could underflow the intended millisecond delay.
- Headphone testing temporarily rewrites many audio-path registers with cache bypass enabled; missed restoration or concurrent control changes would directly affect playback state.
- Firmware threshold properties are cast to `u8` without range validation beyond property presence.
- Button press and release are reported in separate passes, and a final unconditional jack report happens after branch handling; mixed event packets need careful validation on hardware.

## Test and Build Signals

- Built as part of the DA7219 codec object because `da7219.c` includes and calls the AAD entry points; there is no standalone module registration in this file.
- Compile coverage requires the ASoC, I2C, regmap, workqueue, and PM paths used here, including the `CONFIG_PM` conditional suspend/resume declarations.
- Functional validation should include firmware parsing defaults, IRQ event clearing, 3-pole versus 4-pole classification, button press/release reporting, removal during HP test, suspend/resume with inserted headset, and probe error handling.
- There are no in-file KUnit tests or selftests; the strongest signals are kernel build, module probe on DA7219 hardware, ALSA jack reports, and absence of stale work after removal.
