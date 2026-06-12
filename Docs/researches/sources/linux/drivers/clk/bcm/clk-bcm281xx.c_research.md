# Research: sources/linux/drivers/clk/bcm/clk-bcm281xx.c

## Purpose
This file describes BCM281xx clock control units using the shared Kona clock framework. It encodes the clock topology for root, always-on, hub, master, and slave CCUs and delegates actual registration to generic Kona helpers.

## Important APIs/data structures
- `BCM281XX_CCU_COMMON(...)`: macro wrapper that seeds each `struct ccu_data` with BCM281xx-specific naming and register conventions.
- `struct peri_clk_data` blocks for clocks such as `frac_1m`, `hub_timer`, `pmu_bsc`, `tmon_1m`, SDIO, USB/HSIC, UARTB, SSP, BSC, and PWM.
- `struct ccu_data` instances `root_ccu_data`, `aon_ccu_data`, `hub_ccu_data`, `master_ccu_data`, and `slave_ccu_data`.
- Early setup callbacks `kona_dt_*_ccu_setup()` wired to `CLK_OF_DECLARE()`.

## Control flow
The source itself contains no dynamic probe sequence. Instead, DT compatibility matches call the small `kona_dt_*_ccu_setup()` wrappers, each of which forwards the corresponding static descriptor table to `kona_dt_ccu_setup()`. The generic Kona layer then instantiates the clocks exactly as described by the `peri_clk_data` and `ccu_data` tables.

## Dependencies
- Shared Kona clock infrastructure from `clk-kona.h`.
- DT binding indices from `dt-bindings/clock/bcm281xx.h`.
- Early clock registration through `CLK_OF_DECLARE()`.

## Integration points
- Splits BCM281xx clocking into multiple CCUs to mirror the hardware partitioning.
- Reuses the generic Kona registration engine, keeping SoC-specific knowledge in static descriptors rather than driver code.
- Exposes clocks for storage, USB, serial, sensor, and bus peripherals through the per-CCU tables.

## Risks
- Descriptor errors in selector widths, divider ranges, or trigger registers can affect entire groups of clocks because there is little imperative validation here.
- The master and slave CCUs carry many similar descriptors, which makes copy-paste drift a practical maintenance risk.
- Because the runtime logic lives in the shared Kona layer, debugging requires understanding both this declarative file and the generic helper implementation.

## Test/build signals
- Build signal: successful compilation validates the descriptor structures and macros against the Kona framework.
- Boot signal: matching BCM281xx CCU nodes should each publish their clocks through the early `CLK_OF_DECLARE()` path.
- Functional signal: consumers of SDIO, USB/HSIC, UART, SSP, BSC, and PWM clocks should resolve the expected clock names and CCU-managed behavior.
