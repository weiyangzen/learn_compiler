# Research: sources/linux/drivers/leds/leds-st1202.c

## Purpose
This I2C driver supports the STMicroelectronics LED1202 12-channel constant-current LED controller, including per-channel brightness and hardware pattern programming.

## Important APIs/Data Structures
`struct st1202_chip` stores the I2C client, mutex, and fixed array of `struct st1202_led`. Each LED stores its fwnode, class device, chip pointer, active flag, and channel number. Register helpers wrap SMBus byte reads/writes. Pattern helpers write PWM and duration tables across up to eight pattern slots.

## Control Flow
`st1202_probe()` verifies SMBus byte-data support, allocates state, initializes the chip via reset/enable/config writes, parses DT child `reg` nodes, and registers active LEDs. Each active channel is enabled, pattern RAM is cleared, and the LED is registered with brightness, get, pattern set, and pattern clear callbacks. Brightness writes update the current register, while `brightness_set_blocking` toggles channel enable. Pattern set validates length and per-step duration, writes per-channel PWM bytes and shared duration bytes, sets repeat, and starts the pattern sequencer.

## Dependencies
The driver depends on I2C SMBus byte-data operations, OF child parsing, LED class pattern support, mutex cleanup helpers, and module I2C registration. It matches `st,led1202`.

## Integration Points
DT child nodes select channels by `reg`. The LED pattern trigger is the default trigger. LED class callbacks expose both simple brightness and hardware pattern operations.

## Risks
`st1202_dt_init()` indexes `chip->leds[reg]` before checking that `reg` is below 12, so invalid DT can cause out-of-bounds access. Pattern duration registers are shared by pattern index, so multiple LEDs using different durations for the same pattern slot may conflict. Both nonblocking and blocking brightness callbacks are assigned with different semantics, which may be confusing. `st1202_read_reg()` failures in brightness get return zero brightness.

## Test/Build Signals
Build requires I2C and LED pattern APIs. Runtime tests should cover invalid/out-of-range `reg`, all 12 channels, channel enable registers for low/high banks, direct brightness reads/writes, pattern duration bounds, repeat programming, and probe failure cleanup.
