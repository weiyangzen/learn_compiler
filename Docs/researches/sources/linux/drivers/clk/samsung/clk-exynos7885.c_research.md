# Research: sources/linux/drivers/clk/samsung/clk-exynos7885.c

## Purpose

This file implements Common Clock Framework support for Exynos7885 Samsung CMUs. It covers four domains:

- `TOP`: shared PLL sources and distributed clocks for core, peripheral, and FSYS consumers.
- `PERI`: early-boot peripheral clocks needed by timers and low-level serial/peripheral IP.
- `CORE`: interconnect and interrupt-controller related clocks.
- `FSYS`: storage and USB-related clocks, including a USB PLL path.

The file combines early clock registration for boot-critical domains with a later platform-driver path for additional CMUs.

## Important APIs And Data Structures

- `struct samsung_cmu_info`: Used for each domain descriptor, with arrays for PLLs, muxes, dividers, gates, register offsets, and optional `clk_name`.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`: Static topology tables.
- `PLL`, `MUX`, `MUX_F`, `nMUX_F`, `DIV`, `GATE`, and `PNAME` macros from `clk.h`.
- `exynos_arm64_register_cmu(...)`: Common registration helper used by both early init functions and the platform driver probe.
- `CLK_OF_DECLARE(...)`: Used for `TOP` and `PERI`, which must be available early.
- `platform_driver_register`, `of_device_get_match_data`, and `core_initcall`: Used for the later `CORE` and `FSYS` registration path.
- DT clock IDs from `<dt-bindings/clock/exynos7885.h>`.

## Control Flow

The file has two registration models.

Early registration path:

1. `top_cmu_info` is built from two shared PLLs, muxes that distribute their outputs, derived divisors like `dout_shared0_div2/div3/div4/div5`, and downstream gates for CORE, PERI, and FSYS exported clocks.
2. `exynos7885_cmu_top_init()` registers that tree through `CLK_OF_DECLARE`.
3. `peri_cmu_info` then registers early as well, because the file explicitly notes it is needed for the MCT timer.

Platform-driver path:

1. `core_cmu_info` and `fsys_cmu_info` are described later in the file.
2. `exynos7885_cmu_probe()` looks up the matched `samsung_cmu_info`.
3. `exynos_arm64_register_cmu()` registers the domain against the probed DT node.
4. `exynos7885_cmu_init()` registers the driver via `core_initcall`.

Clock graph structure:

- `TOP` is the root distributor. Two shared PLLs feed muxes for `CORE`, `PERI`, and `FSYS`, then dividers shape exported rates such as `dout_core_bus`, `dout_peri_spi0`, or `dout_fsys_mmc_card`.
- `PERI` mostly wraps those top-level outputs in user muxes that can fall back to `oscclk`, then gates clocks for GPIO, HSI2C/I2C, SPI, UART, USI, MCT, SYSREG, and watchdog IPs.
- `CORE` also uses user muxes with `oscclk` fallback, plus a local GIC mux and one bus divider before gating always-on interconnect clocks.
- `FSYS` selects between top-generated bus/storage clocks and `oscclk`, adds a dedicated USB PLL path with an explicit rate table, and gates MMC plus USB30DRD-related clocks.

The `clk_name` field on `PERI`, `CORE`, and `FSYS` advertises the bus clock exported by the domain (`dout_peri_bus`, `dout_core_bus`, `dout_fsys_bus`) to the common registration layer.

## Dependencies

- Linux clock/provider, OF, platform, and module device table infrastructure.
- Samsung-specific helper headers `clk.h` and `clk-exynos-arm64.h`.
- Device-tree ID definitions in `<dt-bindings/clock/exynos7885.h>`.
- Common Samsung PLL backends such as `pll_1417x` and `pll_1418x`.
- Name-based dependencies across domains inside the file, for example `PERI` depending on `dout_peri_*` clocks from `TOP`, `CORE` depending on `dout_core_*`, and `FSYS` depending on `dout_fsys_*`.

The file assumes `oscclk` exists globally and that early domain registration makes root clocks available before later domains probe.

## Integration Points

- Early DT compatibles:
  - `samsung,exynos7885-cmu-top`
  - `samsung,exynos7885-cmu-peri`
- Platform-driver compatibles:
  - `samsung,exynos7885-cmu-core`
  - `samsung,exynos7885-cmu-fsys`
- Consumers include timer/MCT, watchdog, GPIO, I2C/HSI2C, SPI, UART/USI, MMC, and USB drivers.
- `clk_name` values integrate with the generic Samsung arm64 CMU layer as the domain's exported clock anchor.
- The `pll_usb_rate_table` is a notable integration detail because it constrains the USB PLL output to a specific encoded rate configuration.

## Risks

- The split registration model is deliberate but fragile: `TOP` and `PERI` must appear early enough for boot-critical consumers, while `CORE` and `FSYS` rely on later device-model probing.
- Many user muxes allow fallback to `oscclk`. That is useful for safety and bring-up, but an incorrect parent selection can leave hardware running at a much lower rate than expected.
- Several `CORE` gates are marked critical because they cover interconnect and interrupt infrastructure; incorrect gating or parent selection there would be catastrophic.
- `TOP` reuses shared divided outputs across several domains, so a rate change with parent propagation can affect multiple functional blocks at once.
- `FSYS` uses both special mux variants (`MUX_F`, `nMUX_F`) and `CLK_SET_RATE_PARENT` on storage/USB-related paths. Maintenance changes need to preserve rate propagation semantics carefully.
- As with other Samsung clock drivers, the graph depends on exact string naming. Refactors that rename internal clocks without updating all parents will fail at runtime, not during local logic review.

## Test/Build Signals

- Build signals:
  - Kernel compilation verifies the declarative macro usage, clock ID references, and presence of helper APIs.
  - The file's use of multiple registration models means compile-time success alone does not validate init ordering.
- Runtime signals:
  - Early boot success, especially timer availability, is a direct signal that `TOP` and `PERI` registered correctly.
  - Probe of the `exynos7885-cmu` platform driver validates the `CORE` and `FSYS` match table and registration path.
  - MMC and USB functionality are practical smoke tests for the FSYS tree; UART/SPI/I2C/USI use validates the PERI tree.
  - Interrupt-controller stability and system interconnect behavior validate the critical `CORE` clocks.
  - `clk_summary` should show `TOP` roots feeding the later domains through the named `dout_*` exports.
- There are no dedicated tests embedded in the file; the meaningful signals come from kernel boot, driver probe success, and functioning peripherals.
