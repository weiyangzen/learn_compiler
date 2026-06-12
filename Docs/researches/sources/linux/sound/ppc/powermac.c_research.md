# Research: sources/linux/sound/ppc/powermac.c

## Purpose
This file is the module and platform-driver entry point for the legacy PowerMac ALSA driver. It creates the ALSA card, invokes common PMAC detection, dispatches to the selected codec initializer, creates PCM/beep devices, registers the card, and forwards suspend/resume.

## Important APIs/Data Structures
- `snd_pmac_driver` is the platform driver named `snd_powermac`.
- `alsa_card_pmac_init()` registers the platform driver and creates a simple platform device.
- `snd_pmac_probe()` allocates the ALSA card and initializes the detected model.
- Module parameters `index`, `id`, and `enable_beep` control ALSA card identity and optional PCM beep support.
- `snd_pmac_driver_suspend()` and `snd_pmac_driver_resume()` forward PM events to common PMAC helpers.

## Control Flow
Module init registers the platform driver and then registers a synthetic platform device to trigger probe. Probe creates an ALSA card, calls `snd_pmac_new()`, switches on `chip->model`, sets card identity strings, runs the model-specific mixer/codec initializer, creates PCM, optionally attaches beep, registers the card, and stores it as platform driver data. Remove frees the card. PM callbacks fetch the card from device data and call `snd_pmac_suspend()` or `snd_pmac_resume()`.

## Dependencies
The file depends on Linux platform device/driver and module APIs, ALSA card creation, and all model init prototypes from `pmac.h`. It includes `awacs.h` and `burgundy.h` for model context but delegates hardware work to other files.

## Integration Points
`pmac.c` supplies `snd_pmac_new()`, `snd_pmac_pcm_new()`, and PM helpers. AWACS, Burgundy, DACA, and Tumbler init functions are called according to detected model. `beep.c` is invoked when `enable_beep` is true.

## Risks
The synthetic platform device registration returns a pointer that is not checked for failure before module init returns success. Any model initializer failure unwinds by freeing the ALSA card, so codec init paths must clean their partial state through registered card resources. Unsupported model values fail probe with `-EINVAL`.

## Test/Build Signals
Build requires `CONFIG_SND_POWERMAC`. Runtime signals include platform probe execution, correct card driver/short/long names for each model, PCM registration, optional beep control/input device, card removal without leaks, and suspend/resume callbacks running on sleep-capable builds.
