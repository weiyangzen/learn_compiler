# Research: sources/linux/drivers/pinctrl/pinctrl-sx150x.c

## Purpose

`pinctrl-sx150x.c` supports Semtech SX1501 through SX1509 I2C GPIO expanders as Linux pinctrl and GPIO devices. It abstracts several chip register layouts behind a custom regmap bus, exposes GPIO direction/value, generic pin configuration, optional edge interrupts, and special OSCIO output handling for SX1507/8/9 devices.

## Important APIs and Data Structures

- `struct sx150x_device_data` describes each chip variant: model family, register addresses, pin descriptors, GPIO count, pinctrl pin count, and family-specific private registers.
- `struct sx150x_pinctrl` stores the I2C client, pinctrl descriptor/device, gpiochip, custom regmap, cached IRQ mask/sense state, mutex, and selected device data.
- `sx150x_4_pins`, `sx150x_8_pins`, and `sx150x_16_pins` describe GPIO pins plus optional `oscio` for SX150x 789 family.
- GPIO callbacks implement direction, get/set, optional set-multiple, and OSCIO special writes.
- Pinconf supports bias pull-up/down/disable, open-drain or push-pull where available, and output level.
- `sx150x_regmap_reg_read()` and `sx150x_regmap_reg_write()` translate logical 32-bit regmap values into one or more SMBus byte operations.

## Control Flow

`sx150x_probe()` verifies required SMBus functionality, allocates state, obtains chip match data, initializes custom regmap, initializes hardware, registers and initializes pinctrl, fills the gpiochip, optionally installs threaded IRQ support, adds the gpiochip, enables pinctrl, and adds a pin range.

Hardware initialization optionally resets SX150x 789 chips when `semtech,probe-reset` is present, writes family-specific misc/advanced settings, and sets PLD or polarity registers so pins operate in normal GPIO mode.

GPIO direction uses `reg_dir` where set means input and clear means output. Output writes update `reg_data`; OSCIO uses the 789 clock register instead of the data register and is always treated as output.

IRQ support is edge-only. Mask/unmask and type programming update cached `irq.masked` and `irq.sense`, then bus sync writes the mask and sense registers under a mutex. The threaded parent handler reads and clears `reg_irq_src`, then dispatches nested IRQs for active GPIO bits.

The custom regmap read/write path reconstructs logical registers based on chip width. RegSense uses two bits per GPIO and may span two or four bytes. SX1503/SX1506 16-pin sense layout is byte-swizzled by `sx150x_maybe_swizzle()`.

Pinconf reads and writes pull registers, 789 drain register, GPIO level, and OSCIO clock state. Non-789 variants treat push-pull as always true and do not support open-drain.

## Dependencies

- I2C/SMBus byte data operations and I2C device matching.
- Linux regmap with custom read/write callbacks and maple cache.
- Pinctrl, generic pinconf, gpiolib, and gpiochip IRQ infrastructure.
- Device Tree compatible match table for Semtech variants and optional `semtech,probe-reset`.

## Integration Points

- Compatible strings and I2C IDs map directly to variant data for SX1501Q through SX1509Q.
- Pinctrl exposes no custom groups; generic per-pin DT pinconf mapping is used under OF.
- Gpiolib consumers use the gpiochip label from the I2C client name and a pin range tied to the pinctrl device name.
- Parent IRQ, when present on the I2C client, becomes a threaded interrupt that dispatches nested gpiochip IRQs.
- OSCIO is represented as a pin only for SX150x 789 family chips and is integrated as an output-like GPIO with limited pinconf.

## Risks

- Register packing differs substantially across chip families; the custom regmap width and swizzle logic is a high-risk compatibility area.
- `set_multiple` is disabled for 789 devices because OSCIO is not in the normal data register; adding it without locking/register separation would be unsafe.
- IRQ support rejects level interrupts and assumes edge source registers are clear-on-write with the read value.
- `sx150x_pinconf_get()` checks `ret` instead of the masked data for pull-up and pull-down enabled state after successful reads; this path appears suspicious because successful `ret` is zero.
- Probe reset is optional and DT-controlled, so stale hardware state can persist if board firmware leaves unusual settings and reset is not requested.

## Test and Build Signals

- Build signals include I2C, regmap custom bus, pinctrl, gpiolib, and GPIO IRQ APIs.
- Runtime tests should cover at least one 4-, 8-, and 16-pin variant, plus one 789 OSCIO-capable variant.
- Functional tests should verify direction polarity, pull-up/pull-down config, open-drain on 789 chips, output level, RegSense layout for 16-pin chips, and nested edge IRQ delivery.
- DT tests should include each compatible string and optional `semtech,probe-reset` behavior.
