# Research: sources/linux/drivers/leds/flash/leds-max77693.c

## Purpose
This platform driver supports the flash LED block in the Maxim MAX77693 MFD. It can register one or two flash LEDs, optionally combine both current outputs into a joint LED, and provides LED flash class plus optional V4L2 flash support.

## Important APIs/Data Structures
- `struct max77693_led_device` stores platform state, parent regmap, mode masks, current limits, joint-output state, mutex, and two sub-LEDs.
- `struct max77693_sub_led` wraps each `led_classdev_flash`, V4L2 handle, cached timeout, and LED index.
- `struct max77693_led_config_data` carries parsed labels, source usage, current limits, timeouts, boost voltage, and system-voltage thresholds.
- Mode helpers `max77693_add_mode`, `max77693_clear_mode`, and `max77693_set_mode_reg` serialize hardware mode programming.
- Flash callbacks handle brightness, strobe set/get, timeout, and fault reporting.

## Control Flow
Probe retrieves the parent MFD regmap, parses child nodes and configuration, validates/clamps current and timeout values, programs setup registers, initializes a mutex, decides whether FLED1 and/or FLED2 should be registered, initializes each flash class device, and creates corresponding V4L2 subdevices. Runtime operations update torch/flash currents, mode bits, timeout registers, and fault/status reads under the device mutex. Remove releases V4L2 devices and unregisters each registered flash LED.

## Dependencies
The driver depends on `MFD_MAX77693`, OF, LED flash class, parent regmap access, mutexes, and optional V4L2 flash LED class. Kconfig applies the V4L2 module compatibility guard.

## Integration Points
The OF compatible is `maxim,max77693-led`. It is instantiated as a child of the MAX77693 MFD and uses the parent `max77693_dev` regmap. Child node data identifies FLED sources, labels, current limits, and timeout limits. V4L2 external strobe support maps to `MODE_FLASH_EXTERNAL`.

## Risks
Joint-output mode changes current distribution and registration rules: only one logical LED may represent both FLED channels. Allowed mode masks prevent conflicting torch/flash/external modes, so changes to mode logic can introduce unsafe simultaneous states. Error unwinding must release already registered FLED1 when FLED2 registration fails. Configuration validation is critical to keep hardware current limits aligned.

## Test/Build Signals
Build with `CONFIG_LEDS_MAX77693` and parent MFD support. Runtime signals include successful child platform probe under the MFD, one or two LED flash class devices depending on configuration, V4L2 subdevices when enabled, correct current clamping in sysfs ranges, and fault bits reporting over-voltage, short-circuit, or over-current conditions.
