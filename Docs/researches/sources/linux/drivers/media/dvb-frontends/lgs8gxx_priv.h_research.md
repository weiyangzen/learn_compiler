# Research: sources/linux/drivers/media/dvb-frontends/lgs8gxx_priv.h

## Purpose
Provides private state and register-bit definitions for the LGS8GXX family driver.

## Important APIs and Data Structures
`struct lgs8gxx_state` stores the I2C adapter, immutable config, frontend, and current guard interval used by signal-strength logic. Macros define sub-carrier modulation bits, FEC rates, time interleave length, control-frame enable, guard interval encodings, and TS output mode/clock flags.

## Control Flow
No executable control flow exists in the header. The C driver uses these masks while detecting transmission parameters, applying detected mode settings, and configuring transport stream output.

## Dependencies
The header relies on `struct lgs8gxx_config` and `struct dvb_frontend` being visible through surrounding includes in `lgs8gxx.c`.

## Integration Points
Internal only; it binds the public config to the implementation's auto-lock, MPEG mode, and metric code.

## Risks
Misdefined masks would corrupt mode detection and TS output across multiple product variants. The guard interval constants are hardware encodings, while `curr_gi` later stores sample counts, so maintainers must keep encoded and human-scale meanings distinct.

## Test and Build Signals
Build signal is successful compilation of `lgs8gxx.c`. Runtime signal is correct auto-detected modulation/FEC/interleave/guard behavior and valid TS clock mode after init.
