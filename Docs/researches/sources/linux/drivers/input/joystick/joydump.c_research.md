# Research: sources/linux/drivers/input/joystick/joydump.c

## Purpose
This diagnostic gameport driver dumps raw or cooked joystick-port data to the kernel log. It is a debugging aid rather than a normal input device driver.

## Important APIs/data structures
`struct joydump` records a timestamp counter and data byte for each observed transition. `BUF_SIZE` limits captured transitions to 256. The driver uses `gameport_open()`, `gameport_read()`, `gameport_trigger()`, `gameport_cooked_read()`, and printk logging.

## Control flow
`joydump_connect()` prints a banner, tries raw gameport mode, falls back to cooked mode if raw is unavailable, and logs cooked axes/buttons if needed. In raw mode it allocates a buffer, disables IRQs, records the initial byte, triggers the gameport, then captures data changes until the buffer fills or 10 ms expires. It prints each transition with index, delta, and bit pattern. Disconnect just closes the gameport.

## Dependencies
The file depends on the gameport subsystem, delay/timing helpers, kernel logging, and memory allocation. It does not use the input subsystem.

## Integration points
It registers a `gameport_driver` named `joydump`, which will bind to a gameport and emit diagnostic output in syslog/dmesg. It is useful when developing or reverse-engineering other gameport drivers in this directory.

## Risks
Raw capture disables local IRQs while spinning up to 10 ms, which is intrusive on a running system. Logging 256 rows can be noisy. The driver does not register input devices and should not be used as a production joystick handler.

## Test/build signals
Build with gameport support. Runtime signals are the START/DATA/END log banner, cooked fallback output when raw mode is unavailable, and plausible transition deltas when a raw gameport device responds.
