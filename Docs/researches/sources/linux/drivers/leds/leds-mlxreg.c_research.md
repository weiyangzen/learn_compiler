# Research: sources/linux/drivers/leds/leds-mlxreg.c

## Purpose
This file implements the newer Mellanox LED regmap driver. It consumes platform data describing LED register fields and exposes each supported LED through the LED class with brightness, brightness_get, and hardware blink support.

## Important APIs/Data Structures
`struct mlxreg_led_data` binds one `mlxreg_core_data` entry to a LED class device and base color. `struct mlxreg_led_priv_data` stores the platform data, platform device, and mutex for serialized regmap access. `mlxreg_led_store_hw()` and `mlxreg_led_get_hw()` encode or decode LED nibble values using `mask` and `bit` fields. `mlxreg_led_config()` creates LED devices, applies capability filtering, chooses base color from labels, and registers class devices.

## Control Flow
Probe obtains `struct mlxreg_core_platform_data` from platform data, initializes the access mutex, and calls `mlxreg_led_config()`. Configuration iterates platform data entries, optionally checks capability registers, derives base color from the label, builds a `mlxreg:<label>` LED name, registers the LED, and initializes default brightness if requested. Brightness writes map nonzero to the base color and zero to off. Blink accepts only solid default, 3 Hz, or 6 Hz hardware modes.

## Dependencies
The driver depends on `linux/platform_data/mlxreg.h`, regmap, platform devices, LED class APIs, bit rotation helpers, and mutexes. It does not parse DT directly; a parent platform device must provide the regmap and data table.

## Integration Points
Board/platform code supplies `mlxreg_core_platform_data` with register, mask, bit, label, and optional capability fields. User space receives LED class devices named with the `mlxreg:` prefix. The parent regmap is the only hardware access path.

## Risks
The code mutates `data->bit` when a capability field is present, so platform data must be private or safe to modify. Base color inference depends on label substrings (`red`, `orange`, `amber`), which can misclassify unusual labels. Unsupported blink rates return `-EINVAL`; LED core may fall back to software blink only if the call path permits it.

## Test/Build Signals
Build signals include mlxreg platform-data headers and regmap support. Runtime signals include successful capability filtering, dev_info lines showing labels/masks/offsets, correct brightness_get decoding, and regmap writes for solid and blink states.
