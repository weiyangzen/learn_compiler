# Research: sources/linux/drivers/power/reset/restart-poweroff.c

## Purpose
Implements a fallback poweroff handler that requests a machine restart when poweroff is invoked.

## Important APIs/Data Structures
Key functions are `restart_poweroff_do_poweroff`, `restart_poweroff_probe`, and the `restart_poweroff_driver` matching `restart-poweroff`.

## Control Flow
Probe registers a managed `SYS_OFF_MODE_POWER_OFF` handler. When called, the handler invokes the kernel restart path instead of attempting a hardware power cut.

## Dependencies
Depends on OF platform probing and reboot/sys-off APIs.

## Integration Points
Selected by `POWER_RESET_RESTART`; it is useful on systems where shutdown should reset the board into firmware that handles final power state, or where true poweroff is unavailable.

## Risks
This intentionally does not power off, so enabling it on systems expecting S5/off state changes semantics. It must have appropriate sys-off priority relative to real poweroff handlers.

## Test/Build Signals
Build with `POWER_RESET_RESTART`. Runtime tests should call `poweroff` and confirm the platform restarts, and verify it does not override a preferred real poweroff provider unexpectedly.
