# Research: sources/linux/sound/soc/codecs/rt715-sdca-sdw.c

## Purpose
This file is the SoundWire SDCA transport driver for RT715/RT714-family codecs. It defines readable/volatile register policy, byte and MBQ regmaps, SoundWire slave properties, probe/remove, status-driven hardware initialization, and PM cache sync, while delegating component behavior to the RT715 SDCA core.

## Important APIs/data structures
The file defines `rt715_sdca_regmap` and `rt715_sdca_mbq_regmap`, each backed by defaults from `rt715-sdca-sdw.h`. Register access policy helpers separate byte SDCA controls from MBQ vendor/control space. `rt715_sdca_slave_ops` provides `read_prop` and `update_status`. `rt715_sdw_driver` binds SoundWire IDs for RT715 and RT714.

## Control flow
Probe creates MBQ and byte SoundWire regmaps and calls `rt715_sdca_init()` with both regmaps and the slave. `rt715_sdca_read_prop()` enables paging, advertises source ports DP4 and DP6, allocates source DPN properties, sets simple channel prepare state and timeout, and configures clock-stop timeout. On `SDW_SLAVE_ATTACHED`, `rt715_sdca_update_status()` calls `rt715_sdca_io_init()` if hardware is not already initialized. PM suspend switches both regmaps to cache-only and marks them dirty; resume waits for reattach if requested, then syncs byte and MBQ regions.

## Dependencies
The file depends on Linux SoundWire, SDCA register macros, regmap, runtime PM, module infrastructure, and ASoC. It includes `rt715.h` for core RT715 state/prototypes and `rt715-sdca-sdw.h` for SDCA regmap defaults.

## Integration points
The RT715 core implementation supplies `rt715_sdca_init()` and `rt715_sdca_io_init()`, while this file supplies SoundWire registration, port properties, regmaps, and PM handling. It integrates with SoundWire core through `module_sdw_driver()` and with regcache through explicit byte and MBQ sync ranges on resume.

## Risks
This transport file does not implement an interrupt callback, so event handling depends on the RT715 core and SoundWire status path. Port maps must match the DAIs exposed by the core. Resume sync ranges are manually bounded and need updates when new cached SDCA or MBQ registers are added.

## Test/build signals
Build signals include successful linkage with the RT715 SDCA core and valid SDCA regmap defaults. Runtime signals include binding to RT715/RT714 IDs, successful source-port property allocation for DP4/DP6, `rt715_sdca_io_init()` execution on attach, no PM resume timeout, and clean regcache sync for both byte and MBQ maps.
