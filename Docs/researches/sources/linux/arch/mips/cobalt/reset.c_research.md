# Research: sources/linux/arch/mips/cobalt/reset.c

## Purpose
- Implements Cobalt halt and restart behavior and registers a `"power-off"` LED trigger used during machine halt.

## Important APIs and Data Structures
- `power_off_led_trigger` is a simple LED trigger exported within the LED subsystem.
- `cobalt_machine_halt()` lights the trigger and idles forever with interrupts disabled.
- `cobalt_machine_restart()` writes a reset value to `RESET_PORT` and falls back to halt if reset does not complete.

## Control Flow
- `ledtrig_power_off_init()` registers the trigger via `device_initcall`.
- `cobalt_machine_halt()` is a terminal loop; `cobalt_machine_restart()` attempts hardware reset first, then enters the halt path.

## Dependencies
- Depends on the LED trigger subsystem, MMIO access helpers, and `cpu_wait` low-power support.

## Integration Points
- Installed as `_machine_halt` and `_machine_restart` from `setup.c`.

## Risks
- Power-off is not a true hardware shutdown; halt only stops the CPU and relies on board behavior plus LED indication.
- If the reset write is ineffective, the code deliberately never returns.

## Test/Build Signals
- Signals include LED trigger registration and correct visible behavior on halt/restart requests.
