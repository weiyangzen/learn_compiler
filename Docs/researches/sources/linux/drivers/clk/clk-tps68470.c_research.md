# Research: sources/linux/drivers/clk/clk-tps68470.c

## Purpose
This driver exposes the TPS68470 PMIC clock output as a Linux clock. It programs a small set of predefined PLL configurations, enables or tristates the output pair, and registers the result both as a normal clock and as optional named clkdev aliases for camera-related consumers.

## Important APIs and data structures
- `struct tps68470_clkout_freqs` is the built-in table of supported output rates and the exact divider values needed for each one.
- `struct tps68470_clkdata` stores the registered `clk_hw`, PMIC regmap, and current rate.
- `tps68470_clk_cfg_lookup()` finds the nearest supported rate table entry.
- `tps68470_clk_ops` implement prepare/unprepare, recalc, determine-rate, and set-rate.

## Control flow
- `tps68470_clk_probe()` allocates state, pulls the PMIC regmap from the parent MFD device, sets an initial default rate using the first table entry, registers the clock, registers a default clkdev alias, and optionally registers additional consumer aliases from platform data.
- `tps68470_clk_determine_rate()` rounds requests to the nearest predefined table entry.
- `tps68470_clk_set_rate()` requires an exact table match and then writes all PLL-related dividers plus drive-strength and source configuration registers before updating the cached rate.
- `tps68470_clk_prepare()` enables both PLL outputs, sets the PLL enable bit, and waits 4 ms because the PMIC lock bit is not a reliable true-lock signal.
- `tps68470_clk_unprepare()` disables the PLL first and then tristates the outputs.
- Initialization uses `subsys_initcall()` rather than ordinary module init so the clock driver registers early enough for ACPI camera sensor probe ordering.

## Dependencies
- Linux common clock framework and clkdev alias registration.
- Parent MFD driver providing a `regmap`.
- Platform data from `linux/platform_data/tps68470.h` for optional consumer alias lists.

## Integration points
- Parent device must already have stored the TPS68470 regmap in its driver data.
- The driver name and default clock name are both `tps68470-clk`.
- Optional platform-data consumers can bind to the exported clock through custom `consumer_con_id` and `consumer_dev_name` aliases.

## Risks
- Only three hard-coded output rates are supported; nearest-rate rounding in `determine_rate()` can make requests look satisfiable when `set_rate()` will later reject non-exact matches.
- Prepare assumes a fixed 4 ms wait is sufficient because hardware lock reporting is not trustworthy.
- The clock is flagged `CLK_SET_RATE_GATE`, so rate changes while enabled are intentionally blocked; callers must follow that contract.

## Test/build signals
- Registered as a platform driver with early `subsys_initcall()`, which is itself a signal that boot ordering matters.
- Runtime success is mainly probe completion, correct clkdev alias registration, and successful PMIC register writes for one of the supported predefined frequencies.
- There are no selftests in this file.
