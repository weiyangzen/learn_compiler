# Research: sources/linux/drivers/memory/ti-aemif.c

## Purpose
This file implements the Texas Instruments Asynchronous External Memory Interface (AEMIF) platform driver. It parses per-chip-select timing properties from device tree, programs AEMIF async bus registers, exports timing validation/programming helpers, and populates child devices after timing setup.

## Important APIs and Data Structures
- Timing bitfield macros encode/decode turnaround, read/write hold, strobe, setup, extended-wait, select-strobe, and bus-width fields.
- `struct aemif_cs_data` stores one chip-select number, timing values, bus width, and mode flags.
- `struct aemif_device` stores the mapped base, clock, clock rate in kHz, chip-select offset, configured chip-select count, chip-select data array, and configuration mutex.
- `aemif_check_cs_timings()` validates timing fields against hardware maximums and is exported.
- `aemif_set_cs_timings()` writes timing fields for a chip select under `config_cs_lock` and is exported.
- `aemif_config_abus()` programs bus-width/config flags and then applies timing values.
- `of_aemif_parse_abus_config()` parses `ti,cs-*` timing and bus properties.
- `aemif_probe()` allocates state, enables the clock, maps registers, parses children, programs chip selects, and populates child devices.

## Control Flow
Probe allocates `aemif_device`, enables the AEMIF clock, computes the register timing clock in kHz, applies a DA850 chip-select offset when needed, maps MMIO, parses each available child node into `cs_data`, programs every parsed chip select, and then calls `of_platform_populate()` for each child. Timing properties are converted from nanoseconds to register cycles by `aemif_calc_rate()` before validation and programming.

## Dependencies
- Uses Linux platform, OF, clock, I/O, module, mutex, and child-population APIs.
- Includes `linux/ti-aemif.h` for exported timing structures and external API declarations.
- Compatible strings are `ti,davinci-aemif` and `ti,da850-aemif`.

## Integration Points
- Child bus devices are intentionally populated only after AEMIF timing registers are configured.
- Other kernel drivers can call exported `aemif_check_cs_timings()` and `aemif_set_cs_timings()`.
- Device-tree child nodes provide `ti,cs-chipselect`, timing properties in ns, `ti,cs-bus-width`, and boolean mode flags.
- The platform clock controls timing conversion and must be valid before parsing.

## Risks
- `aemif_set_cs_timings()` checks `cs > aemif->num_cs`; valid chip-select range handling depends on callers passing the local index used by this driver.
- Bad DT timing values fail validation and abort probe.
- The driver assumes one user per chip select for the main probe programming path, while exported timing writes are mutex-protected.
- Incorrect clock rate produces systematically wrong timing register values.

## Test and Build Signals
- Build signal is successful compilation with `linux/ti-aemif.h`.
- Probe tests should cover both compatible strings, chip-select offset handling, 8/16-bit bus width, and each optional timing property.
- Runtime validation should confirm child devices probe only after AEMIF registers contain expected timing/config values.
