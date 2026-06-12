# Research: sources/linux/drivers/input/joystick/gamecon.c

## Purpose
This parallel-port driver supports multiple console controllers through homebrew adapters: NES, SNES, SNES mouse, N64, multisystem joysticks, PlayStation controllers, and DDR pads. It can handle up to five devices on a configured parport.

## Important APIs/data structures
`struct gc_config` stores module parameter maps, `struct gc` owns the pardevice, pads, timer, counts per controller type, and mutex, and `struct gc_pad` records each input device and controller type. Protocol-specific helpers implement N64 commands/rumble, NES/SNES serial reads, multisystem reads, and PSX command exchange.

## Control flow
`gc_init()` validates `map` parameters and registers a parport driver. `gc_attach()` binds configured parports, registers an exclusive pardevice, creates per-pad input devices through `gc_setup_pad()`, and tracks type counts. Input open claims the parport and starts a periodic timer. `gc_timer()` polls protocols in a deliberate order, processes packets for all matching pads, reports events, and reschedules itself.

## Dependencies
The driver depends on parport, input, timer polling, mutexes, microsecond delay loops, and optional memless force feedback for N64 rumble through `input_ff_create_memless()`.

## Integration points
Configuration is by module parameters `map`, `map2`, and `map3`, where each value is `<parport#>,<pad1>,...`. Input devices use `BUS_PARPORT`. N64 force feedback integrates with the input FF API; PSX delay is tunable via `psx_delay`.

## Risks
Incorrect pad types can cause wrong line toggling and bogus reports. N64 devices are sensitive to read order and bus timing; the code comments note that other reads can confuse them. `gc_setup_pad()` increments `pad_count` before all initialization finishes, so error paths around FF setup need careful handling.

## Test/build signals
Build with parport/input and FF support for N64 rumble. Runtime signals include exclusive parport claim, timer polling after open, correct per-pad capability maps, N64 rumble upload/playback behavior, and successful detach cleanup for all registered pads.
