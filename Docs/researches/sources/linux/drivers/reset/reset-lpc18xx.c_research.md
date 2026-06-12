# Research: sources/linux/drivers/reset/reset-lpc18xx.c

## Purpose
This file implements the NXP LPC18xx/43xx reset generation unit, including restart handling.

## Important APIs/data structures
`struct lpc18xx_rgu_data` stores MMIO base and reset-controller device. Register constants define control and active-status registers. `lpc18xx_rgu_ops` supports assert, deassert, reset, and status.

## Control flow
Probe maps the RGU resource, deasserts M0 sub/application core resets before registration, exposes 64 reset lines, registers the reset controller, and installs a restart handler. Reset operations compute register and bit from the ID; restart asserts the core reset bit.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, delay helpers, sys-off restart APIs, and reset-controller APIs.

## Integration points
The OF compatible is `nxp,lpc1850-rgu`. Kconfig `RESET_LPC18XX` defaults to `ARCH_LPC18XX`.

## Risks
Probe modifies M0 core reset state before registering the controller. The restart handler is best-effort; failure to register only logs a warning.

## Test/build signals
Built by `CONFIG_RESET_LPC18XX`. Runtime signs include reset-controller registration and optional restart-handler registration.
