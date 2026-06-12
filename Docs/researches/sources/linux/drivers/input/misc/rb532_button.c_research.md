# Research: sources/linux/drivers/input/misc/rb532_button.c

## Purpose
Routerboard 532 S1 button driver. It polls a board-specific GPIO and reports it as `BTN_0`.

## Important APIs/Data Structures
`struct rb532_button` stores the GPIO descriptor. Board-specific helpers `set_latch_u5()` and `rb532_gpio_set_func()` temporarily switch the shared GPIO pin away from UART alternate function so the button can be sampled.

## Control Flow
Probe obtains the `"button"` GPIO, creates an input device, sets `BTN_0`, configures input polling every 100 ms, and registers the device. Each poll disables the UART latch, sets the GPIO as input, reads the value, restores alternate function and UART latch, then reports the read state.

## Dependencies
Depends on RB532/RC32434 board headers, GPIO descriptor APIs, platform device setup, and input polling helpers.

## Integration Points
Integrates with board-level latch and GPIO function control rather than generic firmware description alone. Userspace sees a host-bus input button.

## Risks
The GPIO is multiplexed with UART input, so polling briefly changes hardware function and can interfere with serial activity. The comment says the electrical value is inverted, but the function returns the raw read value; board wiring assumptions are critical.

## Test/Build Signals
Build requires the RB532 architecture headers. Runtime checks include stable polling, correct `BTN_0` polarity on press/release, and no UART regression while polling.
