# Research: sources/linux/drivers/leds/rgb/leds-ncp5623.c

## Purpose
This I2C driver supports the ON Semiconductor NCP5623 triple-output RGB LED driver as a single multicolor LED with hardware dimming-step pattern support.

## Important APIs/Data Structures
`struct ncp5623` stores the I2C client, multicolor class device, mutex, current brightness, and a jiffies delay used to block overlapping fades. Register macros encode command function bits into the byte written over SMBus.

## Control Flow
Probe allocates state, finds the required `multi-led` child node, counts and parses subled child `color` and `reg`, initializes the multicolor class device with brightness and pattern callbacks, and registers it. Brightness set refuses updates while a previous fade is in progress, writes each channel PWM intensity, clears dimming time, writes global current brightness, and updates cached brightness. Pattern set supports one brightness transition: it validates the duration step, chooses upward/downward/direct register, writes target brightness and dim time, computes a busy delay, and updates cached brightness. Remove clears delay, disables dimming time, unregisters, and destroys the mutex.

## Dependencies
The driver depends on I2C SMBus byte writes, LED multicolor class, firmware node APIs, mutexes, and jiffies timing helpers. It matches `onnn,ncp5623`.

## Integration Points
Firmware must provide a `multi-led` node with child color channels. LED pattern trigger integration is defaulted through `default_trigger = "pattern"`.

## Risks
Probe does not validate `num_subleds` against the hardware's three outputs. Brightness set writes `subled_info[i].intensity` rather than calculating color components from requested brightness, so color/intensity semantics are narrow. Pattern set reads only `pattern[0]` and does not validate `len`. Shutdown destroys the mutex, and remove also destroys it, so lifecycle ordering must avoid double destruction. The special brightness-difference delay calculation has hardware-specific uncertainty documented in comments.

## Test/Build Signals
Build with I2C and multicolor LED class. Runtime tests should cover required `multi-led` node, three-channel parsing, brightness writes, fade duration multiples of 8 ms up to 240 ms, busy rejection during fades, remove cleanup, and shutdown retain behavior.
