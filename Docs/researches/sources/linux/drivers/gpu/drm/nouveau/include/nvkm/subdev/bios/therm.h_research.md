# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/therm.h

## Purpose
This VBIOS parser header declares helpers for thermal sensor, fan, threshold, and trip-point BIOS records. It describes the small parsed record structures returned by the parser and the table/entry lookup routines used by Nouveau BIOS consumers.

## Important APIs/Data Structures
- Data structures: `nvbios_therm_threshold`, `nvbios_therm_sensor`, `nvbios_therm_trip_point`, `nvbios_therm_fan`, `nvkm_bios`.
- Enums: `nvbios_therm_fan_type`, `nvbios_therm_fan_mode`, `nvbios_therm_domain`.
- Functions/prototypes: `nvbios_therm_sensor_parse`, `nvbios_therm_fan_parse`.
- Macros/constants: `__NVBIOS_THERM_H__`, `NVKM_TEMP_FAN_TRIP_MAX`.

## Control Flow
The header itself has no executable flow; it defines parser entry points that parse or match decoded records. Callers pass an `nvkm_bios` plus table indices or offsets, receive compact record structs, and then feed those decoded values into display, memory, power, thermal, or firmware setup paths.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by the BIOS subdevice and the consumers of decoded VBIOS data. Display routing, clock setup, memory timing, thermal/fan control, voltage policy, and firmware bootstrap code call these helpers instead of open-coding offsets for thermal sensor, fan, threshold, and trip-point BIOS records.

## Risks
Risks center on versioned VBIOS data. Incorrect offset, stride, version, or count handling in implementations of these prototypes can misconfigure hardware. Because the structs are compact parsed views of firmware tables, adding fields or changing types can break downstream assumptions about thermal sensor, fan, threshold, and trip-point BIOS records.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes from successful VBIOS parsing on affected boards and absence of table-version warnings or bad hardware configuration.
