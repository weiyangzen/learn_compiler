# Research: sources/linux/drivers/input/misc/iqs269a.c

## Purpose

This file implements the Azoteq IQS269A capacitive touch controller driver. It configures channels, sliders, hall sensing, ATI calibration, event masks, and power modes from firmware properties, then reports channel events, slider gestures/raw positions, and optional hall switches through Linux input devices.

## Important APIs/Data Structures

`struct iqs269_private` stores the I2C client, regmap, input devices, parsed keycodes, switch descriptors, system register image, version info, OTP option, mutex, ATI completion, active channel number for sysfs, hall enable state, and ATI state. `struct iqs269_sys_reg` mirrors the device's configuration register block, including general settings, filter/rate/timeout fields, masks, slider selections, and per-channel `struct iqs269_ch_reg` data.

Static descriptors in `iqs269_events[]` map prox/touch/deep events to masks, state offsets, direction handling, and threshold offsets. The driver exposes sysfs attributes for counts, hall bin, hall enable, channel number, RX enable, ATI mode/base/target, and ATI trigger.

## Control Flow

Probe allocates state, creates a 16-bit-value regmap, initializes locking and the ATI completion, reads match data for OTP option, reads and validates version information, parses firmware properties into the system register image, writes device configuration with `iqs269_dev_init()`, initializes input devices, requests a threaded IRQ, waits for ATI completion, and registers the keypad input device.

Property parsing starts from current chip settings, applies global filter/rate/timeout/misc properties, handles OTP touch-and-hold behavior, parses each child channel node, builds active/reseed/blocking/slider masks, assigns keycodes and switch codes from event child nodes, configures channel engine fields and ATI settings, reads slider keycodes, configures gesture timeouts and thresholds, sets event mode, and requests REDO_ATI plus ACK_RESET.

The IRQ handler calls `iqs269_report()`. Reporting reads system flags and event state. If the device shows reset, it reinitializes registers. If ATI is in progress, it returns without reporting. Otherwise it optionally reads raw slider coordinates, reports slider gestures or raw `BTN_TOUCH`/`ABS_X`, reports channel key or hall switch states for all event descriptors, syncs input devices, and completes `ati_done`.

Sysfs reads that perform unsolicited I2C access disable the IRQ temporarily, wait for RDY deassertion, and re-enable IRQ. Writing sysfs tuning values updates the cached register image and marks ATI stale. `ati_trigger` reinitializes the device and waits up to two seconds for ATI completion.

## Dependencies

The driver depends on I2C, regmap, input core, firmware-node/device-property parsing, completions, mutexes, IRQ threading, sysfs attribute groups, and OF matching for `azoteq,iqs269a`, `azoteq,iqs269a-00`, and `azoteq,iqs269a-d0`.

## Integration Points

Firmware child nodes define channel configuration and event keycodes. The top-level device properties define global sensing, slider, gesture, hall, and suspend behavior. Userspace sees a keypad input device plus zero, one, or two slider input devices. Sysfs exposes calibration and live-count controls on the I2C device. Suspend and resume write the general settings register to enter or leave the configured power mode.

## Risks

Most behavior is property-driven, so invalid firmware values fail probe. The driver maintains a cached configuration image; sysfs changes affect cached state and require ATI re-trigger to become current. Hall mode repurposes dedicated channels and changes whether events become keys or switches. Unsolicited reads require IRQ masking and RDY wait timing; missing that pattern can cause interrupt storms or stale reads. Device watchdog resets trigger reinitialization from cached state.

## Test/Build Signals

Build requires I2C, regmap, input, OF/property, and sysfs support. Runtime validation should cover product-number rejection, property parsing errors, ATI completion within two seconds, keypad registration after initial states, slider raw and gesture modes, hall switch reporting, sysfs tuning and ATI retrigger, reset recovery, and suspend/resume power-mode writes.
