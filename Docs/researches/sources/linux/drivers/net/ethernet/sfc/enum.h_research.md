# Research: sources/linux/drivers/net/ethernet/sfc/enum.h

## Purpose
Defines shared SFC enumerations and masks for loopback modes and reset types.

## Important APIs/Data Structures
- `enum efx_loopback_mode` enumerates no-loopback, internal controller loopbacks, PHY loopbacks, cross-port loopback, and wireside loopbacks.
- Loopback masks such as `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, and `LOOPBACKS_EXTERNAL(_efx)` classify modes.
- Helper macros such as `LOOPBACK_MASK()`, `LOOPBACK_INTERNAL()`, `LOOPBACK_EXTERNAL()`, `LOOPBACK_CHANGED()`, and `LOOPBACK_OUT_OF()` test mode transitions.
- `enum reset_type` distinguishes reset methods/scopes and reset reasons.

## Control Flow
This header has no function bodies. Macro expressions compute loopback classifications and transition checks at call sites.

## Dependencies
- Consumers must provide an `efx` object with `loopback_mode` and `loopback_modes` fields for loopback macros.
- Reset names and behavior are implemented in `efx_common.c` and NIC type callbacks.

## Integration Points
- Loopback enums feed ethtool self-tests, PHY/MAC reconfiguration, and loopback mode reporting.
- Reset types drive watchdog, MCDI timeout, PCI error recovery, and scheduled reset handling.
- `efx_common.c` contains string tables that must stay synchronized with these enum values.

## Risks
- Comments explicitly require loopback defines to stay aligned with enum ordering; bitmask expressions depend on numeric values.
- `RESET_TYPE_MCDI_TIMEOUT` is treated as a method despite being outside the normal scope hierarchy, so reset pending-bit clearing has special handling.
- Typographical changes to enum names affect many user-visible diagnostics and switch statements.

## Test/Build Signals
- Build coverage catches missing enum values in switch statements and string tables.
- Runtime signals include ethtool loopback tests, reset scheduling logs, watchdog reset, and MCDI timeout recovery.
