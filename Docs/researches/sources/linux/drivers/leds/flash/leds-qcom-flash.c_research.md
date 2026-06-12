# Research: sources/linux/drivers/leds/flash/leds-qcom-flash.c

## Purpose
This platform driver supports Qualcomm SPMI PMIC flash LED modules with 3-channel or 4-channel hardware. It registers logical torch/flash LEDs that can map to one or more hardware channels and enforces current, timeout, and thermal/current-limit constraints.

## Important APIs/Data Structures
- `struct qcom_flash_data` stores hardware type, revision, channel count, regmap fields, torch clamp, LED count, mutex, and V4L2 handles.
- `struct qcom_flash_led` stores channel ids/count, torch/flash currents, timeout, flash class device, and pointer to shared hardware data.
- `reg_field` tables describe register layouts for PMI8998-style 3-channel, PM8150-style 3-channel, and 4-channel hardware.
- Core helpers include `set_flash_module_en`, `update_allowed_flash_current`, `set_flash_current`, `set_flash_timeout`, and `set_flash_strobe`.
- LED flash ops include brightness, timeout, strobe set/get, and fault reporting.

## Control Flow
Probe gets the parent regmap, reads the module base address from `reg`, verifies type/subtype registers, selects the matching register-field table, applies the base offset, bulk-allocates regmap fields, validates child count, and registers each child LED. Each child parses `led-sources`, converts one-based channel ids to zero-based ids, reads torch current, optionally reads flash current and timeout to enable flash capability, registers an LED flash class device, and optionally creates a V4L2 flash device. After all children register, probe writes the computed shared torch clamp.

## Dependencies
The driver depends on an SPMI PMIC MFD parent or compile testing, OF, LED class/flash class, regmap/regmap fields, mutexes, and optional V4L2 flash LED class. Kconfig selects `REGMAP`.

## Integration Points
The OF compatible is `qcom,spmi-flash-led`. The parent node supplies `reg` as the flash module base. Child nodes supply `led-sources`, required `led-max-microamp`, and optional flash properties `flash-max-microamp` and `flash-max-timeout-us`; the absence of flash current leaves a torch-only LED class device.

## Risks
`led-sources` are one-based and must not exceed detected hardware channels. Current limiting depends on channel count, total flash current maximum, and hardware thermal derating; mistakes can overstate allowed current. Probe subtype detection is strict and rejects unsupported modules. The release loop indexes by `leds_count`, so cleanup behavior deserves attention if V4L2 allocation logic changes.

## Test/Build Signals
Build with `CONFIG_LEDS_QCOM_FLASH`. Runtime signals include type/subtype register validation, successful regmap-field allocation, child LED registration with expected torch/flash ranges, final torch clamp write, V4L2 flash subdevice creation when enabled, and fault reports from the hardware status fields.
