# Research: sources/linux/drivers/pps/clients/pps-ldisc.c

## Purpose
This file implements the PPS TTY line discipline. It turns carrier-detect changes reported by a serial TTY into assert/clear PPS events.

## Important APIs/Data Structures
Important objects are `pps_ldisc_ops`, saved `alias_n_tty_open`/`alias_n_tty_close`, and callbacks `pps_tty_open()`, `pps_tty_close()`, and `pps_tty_dcd_change()`. It uses `pps_lookup_dev()` with the TTY pointer stored as `lookup_cookie`.

## Control Flow
Module init inherits N_TTY operations, overrides open/close and `dcd_change`, assigns line discipline number `N_PPS`, and registers it. Opening the line discipline registers a PPS source named after the TTY and then opens the inherited N_TTY ldisc. DCD changes timestamp immediately and emit assert or clear events. Close calls the inherited close and unregisters the PPS source.

## Dependencies
The file depends on TTY/serial core support, N_TTY operation inheritance, and the PPS core lookup-cookie mechanism.

## Integration Points
It integrates with serial devices through `N_PPS` and with PPS through `/dev/ppsN`. `MODULE_ALIAS_LDISC(N_PPS)` allows module autoload for the line discipline.

## Risks
The file notes convoluted ldisc locking and uses WARN checks around lookup failure. The lookup-cookie mechanism is described in `pps.c` as a limited-purpose interface; adding more users would require care.

## Test/Build Signals
Build requires `CONFIG_PPS_CLIENT_LDISC` and `TTY`. Runtime signals include successful `PPS line discipline registered` and PPS events on serial DCD transitions.
