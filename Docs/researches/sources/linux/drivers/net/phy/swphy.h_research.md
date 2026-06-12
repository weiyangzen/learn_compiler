# Research: sources/linux/drivers/net/phy/swphy.h

## Purpose
This header declares the software PHY emulation helpers implemented in `swphy.c`.

## Important APIs and data structures
It forward-declares `struct fixed_phy_status` and declares `swphy_validate_state()` and `swphy_read_reg()`.

## Control flow
There is no executable control flow. Callers validate a fixed PHY status with `swphy_validate_state()` and read emulated MII registers with `swphy_read_reg()`.

## Dependencies
The header relies on the fixed PHY status type being defined by including code and uses a standard include guard.

## Integration points
It is included by software/fixed PHY code that needs the emulation interface without exposing `swphy.c` internals.

## Risks
The header exposes only minimal declarations; behavioral risk is in whether callers validate state before using `swphy_read_reg()`.

## Test and build signals
Build signals are successful inclusion by `swphy.c` and any fixed PHY users. Runtime signals are covered by software PHY emulation tests for register reads and validation.
