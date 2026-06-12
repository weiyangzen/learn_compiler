# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/base.c

## Purpose
Implements the generic ICC sense subdev that reads board current/voltage sensor definitions from BIOS, creates sensor objects, groups them by rail, and reads aggregate power/current data over I2C.

## Important APIs/Data Structures
Important functions include `nvkm_iccsense_read_all`, `nvkm_iccsense_dtor`, `nvkm_iccsense_create_sensor`, `nvkm_iccsense_get_sensor`, `nvkm_iccsense_oneinit`, `nvkm_iccsense_init`, `nvkm_iccsense_ctor`, and `nvkm_iccsense_new_`. Data structures come from `priv.h`: sensors, rails, and the main `nvkm_iccsense` list state.

## Control Flow
Oneinit parses BIOS ICC sense and power-budget tables, creates sensors for referenced external devices, associates them with rails, and stores calibration/configuration data. Init locates I2C buses/devices needed by sensors. Read paths iterate rails/sensors and accumulate readings.

## Dependencies
Depends on BIOS extdev, ICC sense, and power-budget parsers plus the I2C subdev for sensor communication.

## Integration Points
Connects board firmware data to runtime power/current monitoring. The GF100 file supplies the generation constructor while this core handles most behavior.

## Risks
BIOS table interpretation and I2C address matching are board-specific. Missing sensors, bad calibration, or unavailable I2C buses can make power readings absent or misleading.

## Test/Build Signals
Runtime signals include parsed sensor/rail debug output, successful I2C reads from external sensor devices, and sensible power/current values exposed to higher layers.
