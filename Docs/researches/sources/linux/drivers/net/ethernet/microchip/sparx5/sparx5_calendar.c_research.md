# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_calendar.c

## Purpose
This file configures Sparx5 queue-system and DSM calendars from current port bandwidth settings. It converts port speeds to calendar encodings, checks target/core/taxi bandwidth limits, calculates DSM schedules, validates slot spacing, and writes calendar registers.

## Important APIs/Data Structures
- `sparx5_cal_speed_to_value()` converts `enum sparx5_cal_bw` to Mbps-like values.
- `sparx5_get_port_cal_speed()` maps front and internal ports to calendar bandwidth classes.
- `sparx5_config_auto_calendar()` programs the QSYS auto calendar.
- `sparx5_dsm_calendar_calc()` is the base Sparx5 DSM schedule algorithm.
- `sparx5_config_dsm_calendar()` calls the chip-specific `ops->dsm_calendar_calc` callback and common check/update helpers.
- `sparx5_calendar_init()` is the top-level entry point.

## Control Flow
Initialization first configures the QSYS auto calendar. It scans all front and internal ports, encodes per-port bandwidth into `QSYS_CAL_AUTO()` registers, checks front-port target bandwidth and total core bandwidth, sets grant rate and idle sharing, enables auto mode, and verifies the hardware error bit.

DSM configuration allocates a temporary `sparx5_calendar_data`, iterates all taxis for the chip, calls the chip-specific calculator, validates slot distance constraints, writes the programmed calendar through `DSM_TAXI_CAL_CFG`, and frees temporary state. On LAN969x the calculator callback is supplied by `lan969x_calendar.c`; on base Sparx5 it can use this file's `sparx5_dsm_calendar_calc()`.

## Dependencies
- `sparx5_main_regs.h` and `sparx5_main.h` for register access, constants, target chip IDs, and port state.
- Chip operation table `sparx5->data->ops`.
- Port configuration bandwidth in `port->conf.bandwidth`.
- Core clock period helpers and internal-port mapping helpers.

## Integration Points
- Called during driver or port initialization when calendars need to match active port bandwidth.
- LAN969x plugs in its own DSM calculator but reuses validation and hardware update.
- QSYS, HSCH, and DSM register programming affects scheduling, pause, and forwarding behavior across the switch.

## Risks
- Bandwidth checks depend on hard-coded target capacity per chip ID; missing new chip IDs return zero and reject configurations.
- DSM algorithms are sensitive to core clock period, speed classes, and slot spacing; corner combinations can fail calendar calculation or validation.
- `sparx5_dsm_calendar_update()` has different double-buffer switching behavior for base Sparx5 versus non-Sparx5 chips.
- Internal ports get special bandwidth treatment; incorrect internal-port mapping can over- or under-reserve bandwidth.

## Test/Build Signals
- Build is part of the base `sparx5-switch.o`.
- Runtime tests should cover each supported core clock, representative chip target IDs, saturated port configurations, empty taxis, and mixed internal/front-port traffic.
- Hardware signals include absence of `QSYS_CAL_AUTO_ERROR`, correct DSM calendar length, and stable traffic under line-rate forwarding.
