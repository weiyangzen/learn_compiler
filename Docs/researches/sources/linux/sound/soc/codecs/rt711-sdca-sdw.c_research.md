# Research: sources/linux/sound/soc/codecs/rt711-sdca-sdw.c

## Purpose
`rt711-sdca-sdw.c` is the SoundWire transport driver for the RT711 SDCA codec. It defines normal and MBQ regmaps, readable/volatile policy, SoundWire slave properties, attach-driven hardware initialization, SDCA interrupt handling for jack/HID events, and runtime/system PM cache handling.

## Important APIs and Data Structures
- `rt711_sdca_sdw_driver` binds SoundWire id `SDW_SLAVE_ENTRY_EXT(0x025d, 0x711, 0x3, 0x1, 0)`.
- `rt711_sdca_slave_ops` provides `read_prop`, `interrupt_callback`, and `update_status`.
- `rt711_sdca_regmap` is a 32-bit register/8-bit value `REGCACHE_MAPLE` SoundWire regmap.
- `rt711_sdca_mbq_regmap` is a named `sdw-mbq` 32-bit register/16-bit value `REGCACHE_MAPLE` SoundWire MBQ regmap.
- `rt711_sdca_readable_register()`, `rt711_sdca_volatile_register()`, `rt711_sdca_mbq_readable_register()`, and `rt711_sdca_mbq_volatile_register()` define legal and live status/control windows, including SDCA controls, HID buffers, and MBQ function blocks.
- PM callbacks manage two regmaps and the SDCA interrupt masks.

## Control Flow
- Probe creates MBQ and normal SoundWire regmaps, then delegates codec allocation and ASoC registration to `rt711_sdca_init()`.
- `rt711_sdca_update_status()` clears `hw_init` on unattach. On attach, it restores SDCA interrupt masks when a jack exists, then calls `rt711_sdca_io_init()` if hardware is not initialized.
- `rt711_sdca_read_prop()` enables paging, declares source ports `0x14`, sink port `0x8`, allocates DPN properties and DP0 properties, sets channel-prepare timeouts, sets clk-stop timeout to 700, and enables wake capability.
- `rt711_sdca_interrupt_callback()` cancels pending jack work, preserves SDCA status bits if needed, locks interrupt-disable state, reads and stores SDCA interrupt status registers, clears SDCA_0 and SDCA_8 flags with retries while checking DP0 cascade status, warns if flags remain, and schedules `jack_detect_work` after 30 ms when cascade status is present and IRQs are enabled.
- Runtime suspend cancels jack/button work and makes both regmaps cache-only.
- System suspend masks SDCA interrupt sources under `disable_irq_lock`, then uses runtime suspend logic.
- Resume either restores masks immediately when there was no unattach request, or waits up to `RT711_PROBE_TIMEOUT` for initialization completion; it then clears cache-only and syncs both regmaps.

## Dependencies
- Depends on the SoundWire core/register APIs, PM runtime, regmap, `rt711-sdca.h`, and `rt711-sdca-sdw.h`.
- Codec-level functions and state (`rt711_sdca_init()`, `rt711_sdca_io_init()`, `struct rt711_sdca_priv`, jack work, calibration lock, and SDCA entity/control constants) are declared outside the listed file in `rt711-sdca.h`.
- Default regmap tables come from `rt711-sdca-sdw.h`.

## Integration Points
- This file is the bus-specific instantiation path for the RT711 SDCA codec implementation.
- SDCA interrupt status feeds jack/HID handling through delayed work owned by the codec-level driver.
- SoundWire enumeration, paging support, DP0 handling, data-port capabilities, wake behavior, and PM state are exposed through `sdw_slave_ops`.
- The two-regmap model separates 8-bit SoundWire/SDCA controls from 16-bit MBQ controls used for volume/gain and vendor blocks.

## Risks
- Interrupt handling is intentionally broad under `disable_irq_lock`; narrowing it can race with system suspend and lose SDCA events.
- The callback cancels pending jack work and preserves `scp_sdca_stat2`; mishandling that state can leave HID ownership or jack events stale.
- Both regmaps must be transitioned together on suspend/resume. Syncing one without the other can restore only part of the codec state.
- Readable/volatile filters must include every SDCA and MBQ control used by the codec-level implementation; missing ranges can break regcache and IO.
- Attach handling restores interrupt masks only when `hs_jack` is present, so early/late jack registration ordering matters.

## Test and Build Signals
- Build should catch missing `rt711-sdca.h` declarations, SDCA macro definitions, and regmap default symbols.
- Enumeration tests should verify attach, unattach, paging support, DP0 setup, and `rt711_sdca_io_init()` dispatch.
- Interrupt tests should cover SDCA_0, SDCA_8, combined cascade, repeated clear retry, system suspend masking, and resume mask restoration.
- PM tests should verify both normal and MBQ regmaps leave cache-only mode and sync after resume, especially after SoundWire unattach/reattach.
