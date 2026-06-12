# Research: sources/linux/sound/soc/codecs/rt715-sdw.c

## Purpose
This file is the SoundWire transport driver for the legacy, non-SDCA RT715 codec. It defines register accessibility, translates logical HD-A style codec registers into SoundWire transactions, declares SoundWire port capabilities, handles attach/status changes, configures bus-clock-dependent codec registers, and owns PM/regcache synchronization.

## Important APIs/Data Structures
The file defines two regmaps: `rt715_regmap`, a 24-bit logical codec map with custom `reg_read`/`reg_write`, and `rt715_sdw_regmap`, a raw 8-bit SoundWire map. The custom I/O callbacks are `rt715_sdw_read()` and `rt715_sdw_write()`. SoundWire integration is through `rt715_slave_ops`, `rt715_sdw_driver`, and the device ID table for Realtek IDs 0x714 and 0x715.

Readable and volatile register filters enumerate legacy HD-A verb, vendor, and private-index addresses. `rt715_read_prop()` declares source ports 4 and 6, wake capability, invalid-initial-parity quirk, and simple channel prepare settings.

## Control Flow
Probe creates the raw SoundWire regmap, creates the logical regmap using the custom callbacks, then calls `rt715_init()`. When SoundWire reports `SDW_SLAVE_ATTACHED`, `rt715_update_status()` calls `rt715_io_init()` unless initialization is already complete. Bus configuration copies the current bus parameters into private state and calls `rt715_clock_config()`.

The custom read/write paths inspect register ranges and compose the multi-byte SoundWire writes required for HD-A verbs, amplifier gain registers, and private index registers. Reads that target HD-A or index space fetch the result from `RT715_READ_HDA_3..0`. Suspend switches the logical regmap to cache-only mode; resume waits for SoundWire initialization if the slave detached, then syncs selected logical register regions.

## Dependencies
The file depends on SoundWire core, SoundWire register definitions, regmap, runtime/system PM, ASoC module registration, and `rt715.h` for private state, register constants, and core init/clock functions. It also depends on default register values from `rt715-sdw.h`.

## Integration Points
It binds as module driver `rt715` through `module_sdw_driver()`. It provides the bus side for the component registered in `rt715.c`, including SoundWire source ports used by the ASoC DAIs. `bus_config` feeds the clock frequency chosen by the SoundWire manager back into the codec core.

## Risks
The custom register translation is brittle: ranges such as 0x7000, 0x8300, 0x9000, and private-index addresses encode protocol assumptions directly. Some paths use the input `*val` while preparing read transactions, so callers must supply initialized storage as regmap expects. Resume syncs only selected regions, which must stay aligned with the readable/cacheable register map. Port bitmap or clock-frequency mistakes can break stream setup even if component registration succeeds.

## Test/Build Signals
Build should include SoundWire, regmap, and ASoC codec support. Runtime signals include successful SDW enumeration for IDs 0x714/0x715, `rt715_io_init()` on attach, valid source port setup on ports 4 and 6, successful 44.1/48 kHz capture through both DAIs, and clean suspend/resume with regcache sync after detach/reattach.
