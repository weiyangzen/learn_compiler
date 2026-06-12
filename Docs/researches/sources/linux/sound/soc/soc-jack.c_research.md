# Research: sources/linux/sound/soc/soc-jack.c

## Purpose
`soc-jack.c` implements common ASoC jack reporting, DAPM pin updates, voltage-zone classification, notifier support, and optional GPIO-backed jack detection. It bridges hardware or driver detection events into ALSA jack reports and ASoC DAPM routing changes.

## Important APIs/Data Structures
- `snd_soc_jack_report()` updates `struct snd_soc_jack` status bits, toggles associated DAPM pins, notifies subscribers, syncs DAPM, and reports to `struct snd_jack`.
- `snd_soc_jack_add_zones()` and `snd_soc_jack_get_type()` manage mic-bias voltage zones represented by `struct snd_soc_jack_zone`.
- `snd_soc_jack_add_pins()` associates `struct snd_soc_jack_pin` entries with a jack and exposes per-pin jack kcontrols.
- `snd_soc_jack_notifier_register()` and `snd_soc_jack_notifier_unregister()` expose a blocking notifier chain for jack status changes.
- Under `CONFIG_GPIOLIB`, `struct snd_soc_jack_gpio` entries use GPIO descriptors, IRQs, delayed work, and PM notifiers to drive jack reports.

## Control Flow
Drivers report jack state through `snd_soc_jack_report()`. The function masks and merges status bits under `jack->mutex`, walks the configured DAPM pins, enables or disables them according to the current status and per-pin inversion, sends the blocking notifier before DAPM sync, then emits the ALSA jack report.

Pin registration validates pin name and mask, adds entries to `jack->pins`, creates jack kcontrols, and immediately replays the last status by calling `snd_soc_jack_report(jack, 0, 0)`. Zone registration adds caller-owned zone entries to `jack->jack_zones`; classification walks zones and returns the first matching jack type.

For GPIO-backed detection, `snd_soc_jack_add_gpios()` validates each entry, obtains descriptors if needed, initializes delayed work, requests rising/falling shared IRQs, optionally enables wake, registers a PM notifier, exports the GPIO for diagnostics, and schedules an initial delayed detection. IRQs and PM resume events both queue `gpio_work()`, which reads the GPIO, applies inversion or an optional `jack_status_check`, and calls `snd_soc_jack_report()`.

## Dependencies
- ALSA jack core for `snd_jack_report()` and jack kcontrols.
- ASoC DAPM for pin enable/disable and sync.
- Linux GPIO descriptor, IRQ, workqueue, PM notifier, and wakeup-event APIs when `CONFIG_GPIOLIB` is enabled.
- ASoC tracepoints for jack report, notification, and IRQ tracing.

## Integration Points
- Codec, machine, or accessory drivers create ASoC jacks and call these helpers to add pins, zones, notifiers, or GPIO detectors.
- DAPM routing uses the pin associations to reflect headset, microphone, line-out, or other jack-dependent paths.
- Electrical detection code can subscribe to jack notifiers to enable secondary detection after mechanical detection.
- GPIO lifecycle can be device-managed through the card device via the devres table.

## Risks
- `snd_soc_jack_report()` can sleep and must not be called from hard IRQ context; GPIO detection correctly defers work.
- GPIO setup has several partial-allocation paths; cleanup order covers IRQ, work, PM notifier, export, and descriptor release.
- Notifier callbacks run while the jack mutex is held and before DAPM sync, so callbacks must avoid recursive jack reporting.
- Caller-owned pin and zone arrays must outlive their registration because the lists store the supplied entries.
- GPIO diagnostics and wake settings can fail independently; wake failures are logged but do not abort GPIO registration.

## Test/Build Signals
- Build coverage should include both `CONFIG_GPIOLIB=y` and disabled-GPIO configurations.
- Functional signals include ALSA jack events, per-pin kcontrols, DAPM pin state transitions, and tracepoint activity.
- GPIO tests should cover initial detection, debounce, inversion, custom `jack_status_check`, suspend/resume redetection, and cleanup through both explicit free and devres release.
