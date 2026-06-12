# Research: sources/linux/include/linux/platform_data/gpmc-omap.h

## Purpose
This header defines platform data for the TI OMAP General-Purpose Memory Controller. It describes per-chip-select memory devices, bus settings, wait pins, and detailed asynchronous/synchronous timing inputs.

## Important APIs/data structures
- `GPMC_CS_NUM` fixes the maximum chip-select count at eight.
- `struct gpmc_bool_timings` stores boolean timing modifiers such as extra delays, same/different-CS cycle spacing, and timing granularity.
- `struct gpmc_timings` contains computed nanosecond/picosecond timing values corresponding to GPMC config registers.
- `struct gpmc_device_timings` carries device datasheet timings in picoseconds plus cycle-count and extra-delay hints.
- Constants define burst lengths, device widths, address/data mux modes, wait-pin polarity, and invalid wait-pin markers.
- `struct gpmc_settings` describes burst, NAND, synchronous read/write, wait monitoring, bus width, muxing, wait pin, and wait polarity choices.
- `struct gpmc_omap_cs_data` describes one chip select, including validity, NAND flag, settings, device timings, computed GPMC timings, child platform device, and pdata size.
- `struct gpmc_omap_platform_data` holds the eight chip-select descriptors.

## Control flow
Platform code fills per-CS settings and timing pointers. The GPMC driver validates active chip selects, derives/programs hardware timing registers, creates or attaches the child platform device for each memory region, and applies NAND/wait/burst/sync behavior.

## Dependencies
The header uses Linux integer, boolean, `UINT_MAX`, and `struct platform_device` types from normal kernel include context. It does not include those headers directly in this file.

## Integration points
OMAP board setup, GPMC controller driver, NAND or external-memory child devices, and timing-calculation code integrate through the chip-select data.

## Risks
Timing units differ: most `gpmc_timings` fields are nanoseconds, `sync_clk` and device timings are picoseconds, and hardware registers use GPMC clock cycles. Wrong bus width, mux mode, wait-pin polarity, or NAND flag can make external memory inaccessible.

## Test/build signals
Build signals include GPMC driver and child devices compiling with these structs. Runtime validation should cover CS programming, child-device creation, NAND access where applicable, wait-pin behavior, and memory read/write timing margins.
