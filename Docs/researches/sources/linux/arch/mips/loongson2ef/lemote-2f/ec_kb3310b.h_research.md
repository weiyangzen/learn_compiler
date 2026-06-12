# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.h

## Purpose
- Defines the KB3310B embedded-controller register map, commands, event IDs, and external helper declarations.

## Important APIs/Data Structures
- Exports the EC access prototypes plus `sci_handler yeeloong_report_lid_status` for higher-level lid reporting.
- Defines the command ports, indexed register ports, many power/fan/battery/display register constants, and the SCI event-number enum starting at `EVENT_LID`.

## Control Flow
- The header contains no executable logic; its main role is to make low-level EC accesses and event interpretation consistent across board files.

## Dependencies
- Shared by `ec_kb3310b.c`, `lemote-2f/pm.c`, and `lemote-2f/reset.c` in the listed subset.

## Integration Points
- It is the contract layer for EC-backed suspend wakeups, reset signaling, fan or battery queries, and LED/display control.

## Risks
- Hard-coded register constants are only correct for the targeted EC firmware; stale definitions would create silent mis-programming rather than compile failures.

## Test/Build Signals
- The best signals are successful EC communication paths and correct interpretation of SCI events such as lid-open notifications.
