# Research: sources/linux/sound/soc/codecs/rt712-sdca-sdw.c

## Purpose
This file is the SoundWire transport driver for the integrated RT712 SDCA codec. It defines SDCA regmap access policy, SoundWire slave properties, SDCA interrupt handling, probe/remove, device IDs, and PM cache management, then delegates component behavior to `rt712-sdca.c`.

## Important APIs/data structures
The key regmap configurations are `rt712_sdca_regmap` for byte SDCA controls and `rt712_sdca_mbq_regmap` for MBQ controls. `rt712_sdca_slave_ops` exposes `read_prop`, `interrupt_callback`, and `update_status`. `rt712_sdca_interrupt_callback()` stores SDCA interrupt status in `struct rt712_sdca_priv`, clears SDCA interrupt flags with retries, and schedules jack detection work.

## Control flow
On probe, the driver creates MBQ and byte SoundWire regmaps and calls `rt712_sdca_init()`. `rt712_sdca_read_prop()` reads base properties, enables paging, advertises source ports DP4/DP8 and sink ports DP1/DP3, allocates DPN property arrays, sets wake capability, and configures a long clock-stop timeout. When attached, `rt712_sdca_update_status()` restores SDCA interrupt masks for registered jacks and calls `rt712_sdca_io_init()` if hardware is not initialized. Interrupt handling cancels pending jack work, reads and clears SDCA INT1/INT2 cascade bits, preserves status needed for HID ownership, and schedules jack detection unless IRQs are disabled.

## Dependencies
This file depends on Linux SoundWire core, SDCA register macros, regmap, runtime PM, ASoC headers, and `rt712-sdca.h`/`rt712-sdca-sdw.h`. It calls `rt712_sdca_init()` and `rt712_sdca_io_init()` from the component file.

## Integration points
It binds multiple RT712-family SoundWire IDs, supplies regmaps and status callbacks to the component implementation, and bridges hardware SDCA interrupts into the component's delayed jack-detection work. PM suspend disables SDCA interrupts during system suspend and sets both regmaps cache-only; resume waits for reattachment when required, re-enables interrupts, and syncs selected byte and MBQ register regions.

## Risks
SDCA interrupt clearing is retry-based and must coordinate with system suspend through `disable_irq_lock`; mistakes can lose jack/button events or schedule work while interrupts are being masked. Property port maps must match DAI port usage in `rt712-sdca.c`. Resume only syncs selected regions, so cache-region boundaries must track any future register additions.

## Test/build signals
Build signals include successful linkage with `rt712-sdca.c` and valid SDCA MBQ regmap support. Runtime validation includes enumeration of RT712 IDs, correct DP1/DP3 sink and DP4/DP8 source properties, SDCA jack interrupts that schedule detection work, no persistent cascade warnings, and clean suspend/resume with interrupt masks restored.
