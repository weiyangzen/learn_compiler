# Research: sources/linux/arch/powerpc/kernel/rtas-proc.c

## Purpose
`rtas-proc.c` exposes selected RTAS firmware controls and telemetry through `/proc/powerpc/rtas/*`. It is a user-space interface layer over clock, power-on scheduling, progress display, sensors, tones, and RTAS-addressable RMO buffer metadata.

## Important APIs/Data Structures
- Init path: `proc_rtas_init()` creates proc entries when running on pSeries and when an `rtas` OF node exists.
- Proc handlers:
  - clock: `ppc_rtas_clock_show()` / `ppc_rtas_clock_write()`
  - poweron: `ppc_rtas_poweron_show()` / `ppc_rtas_poweron_write()`
  - progress: `ppc_rtas_progress_show()` / `ppc_rtas_progress_write()`
  - tone frequency/volume: `ppc_rtas_tone_freq_*()`, `ppc_rtas_tone_volume_*()`
  - sensors: `ppc_rtas_sensors_show()`
  - `ppc_rtas_rmo_buf_show()`
- State structures: `struct individual_sensor`, `struct rtas_sensors`, global `sensors`, `rtas_node`, `power_on_time`, `progress_led`, and cached tone settings.

## Control Flow
- `proc_rtas_init()` checks `machine_is(pseries)`, locates the `rtas` node, and registers all proc files via `proc_create*()`.
- Write handlers parse decimal user input with `parse_number()` and translate it into RTAS calls such as `RTAS_FN_SET_TIME_OF_DAY`, `RTAS_FN_SET_TIME_FOR_POWER_ON`, or `RTAS_FN_SET_INDICATOR`.
- `ppc_rtas_progress_write()` stores the raw string, parses a numeric code with `simple_strtoul()`, and forwards both to `rtas_progress()`.
- `ppc_rtas_clock_show()` issues `RTAS_FN_GET_TIME_OF_DAY` and converts the result with `mktime64()`.
- `ppc_rtas_sensors_show()` loads the `rtas-sensors` property, iterates sensor tokens and instances, queries `get_sensor_state`, and formats values and locations through `ppc_rtas_process_sensor()`, `ppc_rtas_process_error()`, and location parsing helpers.
- `ppc_rtas_rmo_buf_show()` prints the base and size of the RTAS user work area.

## Dependencies
- Depends on RTAS call infrastructure, RTC/time helpers, OF property access, and procfs/seq_file APIs.
- Uses pSeries platform detection and the `/rtas` device-tree node.
- Sensor interpretation depends on a large set of RTAS token constants and IBM-specific `ibm,sensor-*` location properties.

## Integration Points
- Provides a stable procfs interface for privileged user space to control or query RTAS-managed facilities.
- Bridges firmware timekeeping with user-visible Unix time values.
- Exposes the shared RTAS RMO user region, explicitly leaving synchronization to user space.

## Risks
- Proc handlers make firmware calls directly from user-triggered paths; bad inputs can produce firmware errors or long-latency operations.
- Sensor formatting is table-driven and only partially generic; unknown tokens are reported but not deeply handled.
- The RMO buffer interface is intentionally unarbitrated, so concurrent user-space consumers can interfere with one another.

## Test/Build Signals
- `__initcall(proc_rtas_init)` is the initialization hook.
- Successful build and runtime registration depend on pSeries and an `rtas` OF node.
- The file emits kernel warnings on RTAS failures, which are the primary runtime diagnostics for the proc interfaces.
