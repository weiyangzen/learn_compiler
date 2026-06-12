# Research: sources/linux/drivers/s390/char/sclp_tty.h

## Purpose
Declares the shared SCLP tty driver pointer used by console code to map the SCLP console to a tty device.

## Important APIs/Data Structures
Contains one exported declaration: `extern struct tty_driver *sclp_tty_driver;`.

## Control Flow
No standalone flow. `sclp_tty.c` initializes the pointer after registering the tty driver; `sclp_con.c` returns it from the console device callback.

## Dependencies
Depends on `<linux/tty_driver.h>` for `struct tty_driver`.

## Integration Points
Bridges line-mode console registration and tty driver registration.

## Risks
Consumers must tolerate the pointer being unset until tty initialization succeeds. The header intentionally exposes only minimal state.

## Test/Build Signals
Build validates the shared symbol declaration. Runtime signal is `/dev/console` resolving to the SCLP tty when supported.
