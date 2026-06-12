# Research: sources/linux/drivers/block/rnbd/rnbd-log.h

## Purpose
This header centralizes RNBD client and server log formatting so messages consistently identify the exported path and session name associated with an event.

## Important APIs/Data Structures
- `rnbd_clt_log` and `rnbd_srv_log` wrap printk-style functions and prefix messages with `<pathname@sessname>`.
- Convenience macros provide regular and rate-limited variants for info and error logging on both client and server sides.

## Control Flow
There is no runtime control flow beyond macro expansion. Callers pass a logging function such as `pr_err` or `pr_info_ratelimited`, and the macro injects object context into the format string.

## Dependencies
The header includes both `rnbd-clt.h` and `rnbd-srv.h` so the macros can dereference `dev->pathname` and `dev->sess->sessname`. It also depends on standard kernel printk helpers.

## Integration Points
Used throughout RNBD client and server code to reduce duplicated logging boilerplate and make sysfs, mapping, reconnect, and close logs easier to correlate across subsystems.

## Risks
Because this header includes both client and server headers, it creates tight coupling and potential include-cycle fragility. Macro callers must pass the expected object type or logging will compile incorrectly.

## Test/Build Signals
No standalone tests or assertions exist here. Build correctness is mostly whether all RNBD translation units can include the header without circular-definition or macro-expansion failures.
