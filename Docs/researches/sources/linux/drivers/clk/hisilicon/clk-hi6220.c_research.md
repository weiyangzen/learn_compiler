# Research: sources/linux/drivers/clk/hisilicon/clk-hi6220.c

## Purpose
Describes the native Hi6220 clock topology across always-on, system, media, power-management, and ACPU-sctrl blocks. It is the primary DT-time clock provider for the SoC’s static gates, muxes, and dividers.

## Important APIs/Data Structures
Uses shared HiSilicon descriptor arrays for fixed-rate, fixed-factor, separated gate, mux, and Hi6220-specific divider clocks. Key init functions are `hi6220_clk_ao_init()`, `hi6220_clk_sys_init()`, `hi6220_clk_media_init()`, `hi6220_clk_power_init()`, and `hi6220_clk_acpu_init()`.

## Control Flow
Each `CLK_OF_DECLARE`/`CLK_OF_DECLARE_DRIVER` entry maps one compatible string to one init routine. The init routine allocates one `hisi_clock_data` instance with `hisi_clk_init()`, registers the local tables in dependency order, and leaves the onecell provider installed for consumers.

## Dependencies
Depends on `clk.h`/`clk.c` helpers, especially `hisi_clk_register_gate_sep()` and `hi6220_clk_register_divider()`, plus `dt-bindings/clock/hi6220-clock.h` for public IDs.

## Integration Points
The file is split by controller compatible strings such as `hisilicon,hi6220-aoctrl`, `-sysctrl`, `-mediactrl`, `-pmctrl`, and `-acpu-sctrl`. Reset handling is intentionally allowed to coexist for AO with `CLK_OF_DECLARE_DRIVER`, which lets both reset and clock logic probe on the same node.

## Risks
Ordering matters because many later clocks depend on names produced earlier in the same function or in another controller. Several clocks use separated gates and special Hi6220 dividers with mask bits, so porting to new hardware revisions without understanding those semantics can introduce write-side bugs that are not obvious from the declarative tables.

## Test/Build Signals
Registered entirely through early OF clock declarations rather than a platform driver. Boot validation comes from successful provider creation for each compatible block and working downstream consumers such as MMC, UART, media, and DDR-related clocks.
