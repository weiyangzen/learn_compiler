# Research: sources/linux/drivers/media/dvb-frontends/au8522_common.c

## Purpose
This file provides shared AU8522 state management, register access, I2C gate control, LED control, and basic digital power-mode helpers used by AU8522 digital and analog components.

## Important APIs/data structures
- `au8522_writereg()` and `au8522_readreg()` implement 16-bit-register, 8-bit-value I2C access.
- `au8522_i2c_gate_ctrl()` and `au8522_analog_i2c_gate_ctrl()` open or close the tuner I2C gate.
- `au8522_get_state()` and `au8522_release_state()` manage shared hybrid state with `hybrid_tuner_request_state()`.
- `au8522_led_ctrl()` and its helper program optional GPIO LED states.
- `au8522_init()` and `au8522_sleep()` switch the common state into digital mode or digital sleep.

## Control flow
State acquisition is serialized by `au8522_list_mutex` and shared through the hybrid tuner instance list. Register helpers perform I2C transfers and report short transfers. Digital init marks operational mode digital, clears cached tune state, powers the chip, and opens the I2C gate. Sleep ignores requests when analog mode owns the chip, otherwise disables LEDs, powers down, and clears current frequency. LED control enables GPIO output, clears known LED bits, sets the requested state, and disables output when turning off.

## Dependencies
The file depends on I2C, DVB frontend structures, the hybrid tuner helper framework, mutex/list support, and AU8522 private state/register definitions from `au8522_priv.h`.

## Integration points
`au8522_decoder.c` shares the same `struct au8522_state` and calls these exported register/state helpers. The digital AU8522 frontend implementation also uses `au8522_init()`, `au8522_sleep()`, I2C gate, LED, and register helpers.

## Risks
Read failures return the default byte buffer value, so callers must not assume a read byte is valid without observing logs. Mode checks in gate and sleep paths avoid analog/digital collisions but rely on correct `operational_mode` updates by all users. Shared-state lifetime depends on balanced `au8522_get_state()` and `au8522_release_state()` calls.

## Test/build signals
Build requires the hidden `CONFIG_DVB_AU8522` base selected by digital or V4L support. Runtime signals include no I2C transfer errors, correct shared instance messages when digital and analog attach to the same address, gate register `0x106` toggling, and LED GPIO state changes when configured.
