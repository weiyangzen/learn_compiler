# Research: sources/linux/arch/arm/mach-pxa/sharpsl_pm.h

## Purpose
Defines the SharpSL power-management contract shared between the generic Sharp battery driver and board-specific charger backends.

## Important APIs/Data Structures
- `struct sharpsl_charger_machinfo` is the key interface: GPIO numbers, threshold tables, and callbacks for charge/discharge control, temperature measurement, suspend hooks, wake decisions, and device-data reads.
- `struct battery_thresh`, `struct battery_stat`, and `struct sharpsl_pm_status` define the battery percentage tables, externally visible battery state, and the central runtime state block.
- Public helpers are `sharpsl_battery_kick()`, `sharpsl_pm_led()`, and `sharpsl_pm_pxa_read_max1111()`.
- Macro groups define device-data selectors, charger-state values, suspend flags, LED states, and MAX1111 ADC channel IDs.

## Control Flow
This header has no executable flow. Runtime control is driven by `sharpsl_pm.c`, which reads the callback table, updates `sharpsl_pm`, and interprets the threshold arrays declared here.

## Dependencies
Relies on kernel types such as `struct device` and `struct timer_list`, but keeps the board interface local to the SharpSL PM subsystem.

## Integration Points
Included by the shared driver and board files such as `spitz_pm.c`/`spitz.h`. The threshold arrays and callback table are the handshake point between machine code and the generic charger logic.

## Risks
Because callbacks expose low-level charger and wake behavior, mismatched GPIO IDs or threshold tables can misreport AC status, block suspend wakeups, or over/under-charge batteries.

## Test/Build Signals
There are no direct build products from the header. Validation comes from successful compilation of `sharpsl_pm.c` and board PM files and from correct runtime behavior of the callback-backed charger flow.
