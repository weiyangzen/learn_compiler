# Research: sources/linux/sound/soc/soc-ac97.c

## Purpose
This file implements ASoC AC97 support: allocation/registration of AC97 component devices, optional AC97 GPIO exposure, AC97 bus ops registration, and generic pinctrl/GPIO reset handling.

## Important APIs/Data Structures
- `struct snd_ac97_reset_cfg` stores pinctrl states and reset/sdata/sync GPIO descriptors.
- `soc_ac97_bus` is the shared AC97 bus with ops installed by `snd_soc_set_ac97_ops()`.
- `struct snd_ac97_gpio_priv` wraps `gpio_chip`, GPIO output state, and the owning component when `CONFIG_GPIOLIB` is enabled.
- Exported APIs include `snd_soc_alloc_ac97_component()`, `snd_soc_new_ac97_component()`, `snd_soc_free_ac97_component()`, `snd_soc_set_ac97_ops()`, `soc_ac97_ops`, and `snd_soc_set_ac97_ops_of_reset()`.

## Control Flow
Allocation creates an `snd_ac97`, assigns the shared bus, names the device from card number and component name, and initializes the embedded device. New-component setup optionally resets and ID-checks the AC97 device, adds it to the device model, then registers GPIOs. Free removes GPIOs, deletes the device, clears its bus, and drops the reference.

The reset setup parses pinctrl states `ac97-reset`, `ac97-warm-reset`, and `ac97-running`, obtains three indexed `ac97` GPIOs, installs bus ops, and assigns reset callbacks. Warm reset toggles sync; cold reset drives sync/sdata/reset and switches pinctrl states.

## Dependencies
Depends on Linux pinctrl, GPIO descriptor/chip APIs, AC97 core types, and ASoC component register helpers from `soc-component.c`.

## Integration Points
Codec/component drivers call these exported APIs to create AC97 devices and install bus operations. The GPIO callbacks read and update AC97 GPIO registers through `snd_soc_component_read/write/update_bits()`.

## Risks
`soc_ac97_ops` is global and rejects replacing non-NULL ops with another non-NULL ops, so multi-controller scenarios need careful sequencing. Reset configuration is also global. Error unwinding after `device_add()` relies on `put_device()` and may not call `device_del()` in the GPIO failure path.

## Test/Build Signals
Build varies with `CONFIG_GPIOLIB`. Runtime signals include successful AC97 reset/ID read, AC97 device registration, optional GPIO chip registration, and no pinctrl/GPIO lookup errors from `snd_soc_set_ac97_ops_of_reset()`.
