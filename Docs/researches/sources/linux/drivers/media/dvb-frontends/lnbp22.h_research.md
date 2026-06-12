# Research: sources/linux/drivers/media/dvb-frontends/lnbp22.h

## Purpose
This header declares the public attach function and register bit flags for the LNBP22 LNB supply/control driver.

## Important APIs and Data Structures
Macros define enable, voltage select, and plus-one-volt line length compensation bits. `lnbp22_attach()` attaches an LNBP22 controller to an existing DVB frontend.

## Control Flow
Callers pass a frontend and I2C adapter to attach. The disabled-driver stub logs a warning and returns `NULL`.

## Dependencies
The header includes DVB frontend definitions and is implemented by `lnbp22.c`.

## Integration Points
It integrates as a fixed-address SEC voltage controller in a satellite frontend stack.

## Risks
No config struct exists, so board-specific variation is limited. The implementation's fixed address and default register bytes must match the hardware design.

## Test and Build Signals
Build signal is Kconfig reachability. Runtime signal is a non-NULL attach and correct voltage behavior through installed frontend ops.
