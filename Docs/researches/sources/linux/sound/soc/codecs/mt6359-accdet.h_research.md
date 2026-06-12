# Research: sources/linux/sound/soc/codecs/mt6359-accdet.h

## Purpose

`mt6359-accdet.h` defines the public and shared private contract for the MT6359 accessory-detect driver. It names supported headset modes, jack/button masks, debounce and threshold data structures, the driver state structure, and the exported jack-detect enable function with a disabled-build stub.

## Important APIs and Data Structures

`ACCDET_DEVNAME` names the accessory-detect device as `accdet`. `HEADSET_MODE_1`, `HEADSET_MODE_2`, and `HEADSET_MODE_6` are mic-bias/headset wiring modes consumed by the initialization path. `MT6359_ACCDET_NUM_BUTTONS` is four, and `MT6359_ACCDET_JACK_MASK`/`MT6359_ACCDET_BTN_MASK` define the exact `snd_soc_jack_report()` bits used for headphone, headset, and buttons 0 through 3.

`enum eint_moisture_status` defines jack-detect states such as `M_PLUG_IN`, `M_WATER_IN`, `M_HP_PLUG_IN`, `M_PLUG_OUT`, `M_NO_ACT`, and `M_UNKNOWN`. The anonymous debounce-state enum names ACCDET state debounce registers, EINT debounce registers, AUXADC debounce, and inverter debounce.

`struct three_key_threshold` and `struct four_key_threshold` hold voltage thresholds used for button classification. `struct pwm_deb_settings` holds PWM width/threshold, rise/fall delay, ACCDET debounce values, EINT debounce values, and inverter debounce. `struct dts_data` collects all parsed board data, including mic voltage/mode, plug-out debounce, EINT polarity and mode choices, thresholds, moisture-detect settings, and a pointer to `pwm_deb_settings`.

`struct mt6359_accdet` is the driver state shared with the C file. It stores the jack pointer, device, regmap, parsed data, capability flags, IRQ numbers, resource mutex, current jack/button/status fields, calibration voltage, jack-detect status, two work items, and two single-threaded workqueues.

The exported function is `mt6359_accdet_enable_jack_detect(struct snd_soc_component *component, struct snd_soc_jack *jack)`. When `CONFIG_SND_SOC_MT6359_ACCDET` is disabled, the inline fallback returns `-EOPNOTSUPP`.

## Control Flow

This header has no executable control flow beyond the configuration-dependent inline stub. At build time, callers either link to the real exported function from `mt6359-accdet.c` or receive the stub. At runtime, the structures defined here are filled during probe and device-tree parsing, then consumed by IRQ handlers, workqueues, debounce programming, jack classification, and jack reporting in the C file.

## Dependencies

The header includes Linux string/ctype headers and refers to ASoC and regmap-facing types such as `struct snd_soc_jack`, `struct snd_soc_component`, `struct device`, `struct regmap`, `struct mutex`, `struct work_struct`, and `struct workqueue_struct`. In normal use those types are made available by the including C file's Linux and ASoC headers. The jack masks depend on `SND_JACK_HEADPHONE`, `SND_JACK_HEADSET`, and `SND_JACK_BTN_*` definitions.

## Integration Points

The main integration point is the exported jack-detect enable API, which lets another ASoC component or machine path attach a `snd_soc_jack` to this PMIC accessory detector. The config-disabled stub allows callers to compile when the accessory-detect driver is not enabled and handle `-EOPNOTSUPP`.

The data structures are also the internal integration contract between device-tree parsing, PMIC register initialization, IRQ handling, and ASoC jack reporting. Threshold and debounce fields map directly to properties parsed by `mt6359-accdet.c`, while `caps` controls which EINT/key-mode paths are active.

## Risks

Because this header exposes many internal fields, changes to `struct mt6359_accdet` can affect all helper functions in the C file and any external code that incorrectly relies on private layout. Threshold structures assume a specific ordering and unit convention from device tree; wrong ordering causes button misclassification. The disabled-build stub returns a hard `-EOPNOTSUPP`, so callers must not assume jack detection is always available.

Several moisture-detect fields exist in `struct dts_data`, but the listed C file does not use most of them in the observed control flow. That mismatch can mislead integrators into expecting moisture behavior that is not implemented here. The header also uses broad include assumptions for several struct types, so standalone inclusion without the usual kernel/ASoC headers may fail.

## Test and Build Signals

Build signals include successful compilation in both enabled and disabled `CONFIG_SND_SOC_MT6359_ACCDET` configurations, correct resolution or stubbing of `mt6359_accdet_enable_jack_detect()`, and no type visibility errors at include sites. ABI-like review signals include confirming that jack masks still match the button setup in the C file and that threshold/debounce structure sizes match the arrays copied from device tree.

Runtime signals are indirect: correct plug, unplug, headset, headphone, and four-button reports indicate that the masks, state enums, thresholds, and driver state fields are consistent with the implementation. Disabled builds should let callers detect `-EOPNOTSUPP` cleanly without unresolved symbols.
