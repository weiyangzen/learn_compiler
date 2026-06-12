# Research: sources/linux/drivers/media/firewire/Kconfig

## Purpose
Defines Kconfig entries for FireWire-connected DVB adapters, specifically FireDTV and FloppyDTV devices.

## Important APIs/Data Structures
- `config DVB_FIREDTV` is the main tristate option for the firedtv module.
- `config DVB_FIREDTV_INPUT` is a derived boolean enabling input/remote-control support when INPUT and DVB_FIREDTV combinations allow it.
- The whole block is conditional on `DVB_CORE && FIREWIRE`.

## Control Flow
If DVB core and FireWire support are available, the menu exposes FireWire adapter support. Enabling `DVB_FIREDTV` allows the module build. Inside that option, `DVB_FIREDTV_INPUT` follows INPUT availability rather than presenting a user-facing prompt.

## Dependencies
Depends on DVB core and FireWire. Optional input support depends on `INPUT` matching built-in/module compatibility with `DVB_FIREDTV`.

## Integration Points
These symbols control object inclusion in the local Makefile and conditional code paths in `firedtv.h` for remote-control functions.

## Risks
The remote-control option is automatic; mismatched module/built-in combinations are handled by the expression but can be easy to miss when diagnosing missing RC input devices.

## Test/Build Signals
Build matrix should include `DVB_FIREDTV=m/y` and INPUT enabled/disabled. Expected output is a `firedtv` module or built-in object, with `firedtv-rc.o` included only when `CONFIG_DVB_FIREDTV_INPUT` is true.
