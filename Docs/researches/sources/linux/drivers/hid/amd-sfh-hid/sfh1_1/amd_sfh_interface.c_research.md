# Research: sources/linux/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.c

## Purpose
This file implements the SFH 1.1 command interface and exports `amd_get_sfh_info()` so other kernel components can query HPD, ALS, and SRA state.

## Important APIs/Data Structures
- `sfh_interface_init()` installs the SFH 1.1 `amd_mp2_ops` table and stores the global `emp2` pointer.
- `sfh_deinit_emp2()` clears the global pointer during teardown.
- `amd_sfh_wait_response()` polls firmware responses.
- `amd_start_sensor()`, `amd_stop_sensor()`, and `amd_stop_all_sensor()` write SFH 1.1 command registers.
- `amd_sfh_mode_info()`, `amd_sfh_hpd_info()`, and `amd_sfh_als_info()` back the exported `amd_get_sfh_info()`.

## Control Flow
Initialization installs ops and records the active device. Sensor commands write C2P registers and response polling reads P2C registers. External callers pass an `amd_sfh_info` and message type to `amd_get_sfh_info()`, which dispatches to HPD, ALS, or SRA helpers after checking sensor presence flags.

## Dependencies
It depends on AMD PMF public types from `<linux/amd-pmf-io.h>`, MMIO accessors, polling helpers, SFH 1.1 data layout structs, and `amd_sfh_float_to_int()`.

## Integration Points
`amd_sfh_init.c` calls `sfh_interface_init()` and `sfh_deinit_emp2()`. Other kernel code can call the exported `amd_get_sfh_info()` symbol to consume SFH-derived platform, presence, or ambient-light data.

## Risks
The singleton `emp2` means only one active SFH 1.1 device is represented. External queries fail with `-ENODEV` unless the relevant sensor is discovered and enabled. Command polling has a long timeout and depends on firmware behavior.

## Test/Build Signals
Builds must resolve the exported symbol and AMD PMF types. Runtime validation includes successful sensor start/stop responses, correct `amd_get_sfh_info()` results, and expected failures when HPD/ALS/SRA are absent.
