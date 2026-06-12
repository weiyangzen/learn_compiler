# Research: sources/linux/drivers/input/keyboard/cap11xx.c

## Purpose
This I2C driver supports Microchip CAP11xx capacitive touch sensor/key devices. It validates chip identity, configures channel sensitivity/threshold options from DT, registers an input key device, optionally registers per-channel LED class devices, and reports capacitive touch state from threaded IRQs.

## Important APIs/Data Structures
- `struct cap11xx_priv`: per-device state holding regmap, device/input pointers, model descriptor, optional LED objects, channel configuration arrays, signal-guard mask, and flexible `keycodes[]`.
- `struct cap11xx_hw_model`: product ID, channel count, LED count, and feature flags for gain, IRQ polarity, sensitivity control, and signal guard.
- `cap11xx_regmap_config` and `cap11xx_reg_defaults`: 8-bit regmap configuration, register defaults, volatile register classification, and maple cache use.
- Optional `struct cap11xx_led` maps LED class callbacks to `CAP11XX_REG_LED_OUTPUT_CONTROL` bits.

## Control Flow
Probe resolves I2C/OF match data, allocates `cap11xx_priv` sized for the model channels, initializes regmap, reads product/manufacturer/revision registers, initializes key/channel configuration, allocates and configures the input device, initializes optional LEDs, puts the device into deep sleep until opened, registers input, and requests a threaded IRQ.

`cap11xx_init_keys()` processes DT properties such as `microchip,sensor-gain`, IRQ polarity, delta sensitivity, thresholds, calibration sensitivity, signal guard inputs, and `linux,keycodes`, then disables hardware autorepeat. `cap11xx_thread_func()` clears the interrupt condition, reads `CAP11XX_REG_SENSOR_INPUT`, reports each channel's key state, and syncs. Input open/close toggles deep sleep unless LEDs are in use.

## Dependencies
- I2C, regmap, input, OF property parsing, GPIO consumer headers, and optional LED class support.
- OF/I2C IDs for `cap1106`, `cap1126`, `cap1188`, `cap1203`, `cap1206`, `cap1293`, and `cap1298`.

## Integration Points
- Registers an I2C driver named `cap11xx`.
- Exposes an input device named `CAP11XX capacitive touch sensor` with model-derived vendor/product/version IDs.
- Optional child OF nodes register LED class devices with labels/default triggers.

## Risks
- Feature-specific DT properties are accepted with warnings on unsupported models; board authors may think a property is active when it is ignored.
- Calibration and sensitivity validation is strict; invalid power-of-two/range values fail probe.
- The IRQ handler always reports all channel states; noisy hardware or missed interrupt clearing can cause repeated reports.
- Sleep is disabled when LEDs exist to avoid turning off LEDs, which changes power behavior for LED-capable variants.

## Test/Build Signals
- Build should cover I2C/regmap/input and optionally `CONFIG_LEDS_CLASS`.
- Runtime signals include correct product/manufacturer ID reads, input key events on all configured channels, deep-sleep transition on open/close, and LED output-bit toggles when LED class devices are present.
