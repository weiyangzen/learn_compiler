# Research: sources/linux/sound/soc/codecs/rt711-sdw.c

## Purpose
This file is the SoundWire bus glue for the non-SDCA RT711 codec driver. It defines register accessibility, custom SoundWire regmap read/write translation for HDA-style verbs and indexed registers, SoundWire slave properties, interrupt handling, bus clock configuration callbacks, probe/remove, and PM handling.

## Important APIs/data structures
The key regmap configurations are `rt711_regmap` for logical codec access and `rt711_sdw_regmap` for raw SoundWire byte access. `rt711_sdw_read()` and `rt711_sdw_write()` translate 24-bit/verb-style addresses into the codec's SoundWire command sequences. `rt711_slave_ops` wires `read_prop`, `interrupt_callback`, `update_status`, and `bus_config` into the SoundWire core. `rt711_sdw_driver` binds device ID `0x025d:0x711`.

## Control flow
On probe, the driver creates the raw SoundWire regmap, then the logical regmap with custom read/write callbacks, and calls `rt711_init()` from `rt711.c`. `rt711_read_prop()` advertises source ports DP2/DP4 and sink port DP3, configures DPN properties, invalid initial parity quirk, wake capability, and clock-stop timeout. When the slave reaches `SDW_SLAVE_ATTACHED`, `rt711_update_status()` calls `rt711_io_init()`. Interrupts on implementation-defined control port bits schedule jack detection work unless IRQ handling is disabled. Bus parameter changes are cached and sent to `rt711_clock_config()`.

## Dependencies
The file depends on Linux SoundWire core APIs, regmap, runtime PM, module infrastructure, ASoC, and `rt711.h`/`rt711-sdw.h`. It calls component-side APIs defined in `rt711.c`: `rt711_init()`, `rt711_io_init()`, and `rt711_clock_config()`.

## Integration points
The SoundWire core calls this driver's slave ops and probe/remove hooks. The ASoC component is registered by `rt711_init()` after the bus glue supplies regmaps. Runtime PM suspend/resume cooperates with regcache by switching cache-only mode and syncing selected register regions after resume. Jack interrupts cross from `rt711_interrupt_callback()` into delayed work owned by `rt711.c`.

## Risks
The custom HDA/register translation in `rt711_sdw_read()` and `rt711_sdw_write()` is fragile: address mask mistakes can send the wrong two-byte command or read stale HDA result registers. Interrupt disable locking must remain aligned with system suspend to avoid scheduling jack work after the link is quiescing. Resume waits up to `RT711_PROBE_TIMEOUT`; failures there block register cache sync and leave the codec unavailable.

## Test/build signals
Builds should validate the SoundWire regmap callback signatures and exported functions from `rt711.c`. Runtime signals include successful enumeration of the RT711 slave, populated DPN properties, no regmap I/O errors in custom read/write callbacks, jack work scheduled on control-port interrupts, valid clock configuration for supported bus rates, and clean PM suspend/resume with regcache sync.
