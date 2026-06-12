# Research: sources/linux/arch/um/drivers/harddog_user_exp.c

## Purpose
Module-only export shim for the watchdog helper symbols.

## Important APIs/data structures
Conditionally `EXPORT_SYMBOL`s `start_watchdog`, `stop_watchdog`, and `ping_watchdog` when `CONFIG_UML_WATCHDOG` is modular.

## Control flow
No runtime control flow beyond symbol export at link/module load time.

## Dependencies
Depends on `harddog.h` and kernel export macros.

## Integration points
Lets the user-side helper functions remain link-visible when the watchdog is built as a module rather than builtin.

## Risks
Low runtime risk, but removing an export would break modular builds.

## Test/build signals
The relevant signal is a successful module link/load with the expected symbols resolved.
