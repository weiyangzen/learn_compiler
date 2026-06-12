# Research: sources/linux/drivers/input/joystick/turbografx.c

## Purpose
This file implements the TurboGraFX parallel-port joystick interface driver. It uses module parameters to describe up to three parport adapters and up to seven connected devices per adapter, then periodically polls and reports joystick state.

## Important APIs and Data Structures
- `struct tgfx_config` stores one module-parameter mapping: parport number followed by per-device button counts.
- `struct tgfx` stores the parport device, polling timer, input devices, device names/phys paths, active stick bitmask, open-use count, parport number, and mutex.
- Module parameters `map`, `map2`, and `map3` configure adapters and joystick button counts.
- `tgfx_timer()` selects each stick through parport data lines and reads status/control bits into axes/buttons.
- `tgfx_open()` and `tgfx_close()` claim/release the parport and start/stop the polling timer.

## Control Flow
Module init validates that at least one mapping was supplied and registers a parport driver. On matching parport attach, `tgfx_attach()` finds the configured port, registers an exclusive parport device, allocates state, and creates input devices for configured joystick slots with valid button counts. When an input device opens, the parport is claimed, control lines are initialized, and the timer starts. The timer polls all configured sticks every `HZ/100`, reports X/Y and buttons, synchronizes events, and rearms itself. Close stops the timer and releases the parport when the final user closes. Detach unregisters all input devices and the parport device.

## Dependencies
The driver depends on the parport subsystem, input core, timers, jiffies, mutexes, module parameters, and allocation APIs. It uses `BUS_PARPORT` input IDs.

## Integration Points
It registers as a `struct parport_driver` named `turbografx`. User configuration is entirely module-parameter driven, so integration with hardware depends on correct `map*` values. Input devices expose `ABS_X`, `ABS_Y`, and one to five buttons from `tgfx_buttons`.

## Risks
Invalid module parameters can prevent attachment or leave no devices. Polling directly manipulates parport data/control lines and uses a CAVEAT note for control-bit inversion, so hardware wiring assumptions are important. Timer lifetime must stay synchronized with open count and detach; mistakes can race with parport release. There is no automatic hardware detection beyond configured parport number.

## Test and Build Signals
Build requires parport and input support. Runtime testing should load the module with valid and invalid `map*` values, verify parport exclusive claim behavior, check timer polling starts only on open, confirm all configured button counts, and observe `ABS_X/Y` plus button events from each configured joystick.
