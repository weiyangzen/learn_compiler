# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_calendar.c

## Purpose
This file implements LAN969x-specific DSM taxi calendar calculation. It maps physical ports to LAN969x taxis, determines active device speed classes, checks required bandwidth against taxi capacity, chooses a calendar length, and fills the schedule with per-device slots.

## Important APIs/Data Structures
- `lan969x_taxi_ports[][]` maps each of five taxis to up to ten port slots; `99` marks unused slots.
- `enum lan969x_dsm_cal_dev` classifies active ports as 10G, 5G, 2.5G, or other.
- `struct lan969x_dsm_cal_dev_speed` tracks devices, slot count, and spacing gap for one speed class.
- `lan969x_dsm_calendar_calc()` is exported through `lan969x_ops.dsm_calendar_calc`.

## Control Flow
The calculator derives taxi bandwidth from the core clock period and copies the taxi port map into `struct sparx5_calendar_data`. It fills per-taxi speed values via `sparx5_get_port_cal_speed()` and `sparx5_cal_speed_to_value()`, groups active devices by speed, and rejects configurations exceeding taxi bandwidth.

For non-empty taxis, it searches for a calendar length that can fit the required slot counts. It clears the schedule, then for each speed class and device it finds empty slots using `lan969x_dsm_cal_idx_get()`, places entries with the computed gap, and returns the schedule for common update/check code.

## Dependencies
- LAN969x common header and shared Sparx5 calendar helpers.
- `SPX5_DSM_CAL_LEN`, `SPX5_DSM_CAL_EMPTY`, and `struct sparx5_calendar_data` from common Sparx5 code.
- Core clock conversion through `sparx5_clk_period()`.

## Integration Points
- `lan969x.c` installs this function in `lan969x_ops`.
- `sparx5_calendar.c` calls the chip callback from `sparx5_config_dsm_calendar()`, then validates and writes the schedule.
- Port speed state comes from the common Sparx5 port configuration.

## Risks
- Calendar placement uses a simple first-empty/gap strategy; dense combinations can fail with `-ENOENT` even after bandwidth checks pass.
- The port map is fixed and must match LAN969x taxi wiring.
- Invalid or unsupported core clock values can distort taxi bandwidth calculations.
- The function leaves average-distance fields mostly to common assumptions; validation behavior should be checked for LAN969x schedules.

## Test/Build Signals
- Build requires `CONFIG_LAN969X_SWITCH`.
- Runtime tests should cover empty taxis, mixed 10G/5G/2.5G/RGMII loads, bandwidth-overcommit rejection, and all five taxi maps.
- Calendar debug or register dumps should confirm common update code writes the expected schedule length and values.
