# Research: sources/linux/drivers/clk/samsung/clk-artpec9.c

## Purpose

This file describes the ARTPEC-9 SoC clock topology for the Samsung clock framework. Like the ARTPEC-8 file, it is primarily a declarative register map and topology description, but for a newer SoC split into `CMU_CMU`, `BUS`, `CORE`, `CPUCL`, `FSYS0`, `FSYS1`, `IMEM`, and `PERI` domains. It defines PLLs, root muxes, derived dividers, and peripheral/IP gate clocks, then binds those domain descriptions to device-tree compatibles.

## Important APIs and Data Structures

- `struct samsung_cmu_info`: one per domain, packaging the per-domain tables and register inventory.
- Declarative clock descriptor arrays:
  - `cmu_cmu_pll_clks`, `cmu_cpucl_pll_clks`, `cmu_fsys1_pll_clks`
  - `cmu_*_mux_clks`
  - `cmu_*_div_clks`
  - `cmu_*_gate_clks`
- `artpec9_pll_*_rates[]`: explicit rate tables for the audio PLL, CPU cluster PLLs, and FSYS1 PLL. ARTPEC-9 uses these for constrained rate programming rather than pure fixed relationships.
- `PNAME(...)` arrays: define the parent graph by name. ARTPEC-9 uses several parents originating from FSYS1 PLL outputs and shared PLL divisors.
- `artpec9_cmu_probe()` and `artpec9_cmu_of_match[]`: connect the declarative data to the generic Exynos arm64 CMU registration path.
- `artpec9_clk_cmu_imem_init()`: early registration hook for IMEM through `CLK_OF_DECLARE`.

## Control Flow

Boot-time flow starts at `core_initcall(artpec9_cmu_init)`, which registers the `artpec9-cmu` platform driver. Probe calls `artpec9_cmu_probe()`, which resolves the matching `samsung_cmu_info` and delegates registration to `exynos_arm64_register_cmu()`.

Most of the file is static data. `CMU_CMU` provides shared PLLs and top-level distribution clocks. `BUS` and `CORE` are thin domains with user muxes. `CPUCL` is more involved, with two PLLs (`PLL0` and `PLL1`) and separate paths for CPU and SCU-related clocks. `FSYS0` and `FSYS1` split the storage/network/PCIe/USB clocking responsibilities, with `FSYS1` also owning a dedicated PLL used by several top-level muxes. `PERI` supplies UART, SPI, I2C/I3C, and display-side peripheral clocks.

`IMEM` again uses a separate early-init path via `CLK_OF_DECLARE`, which suggests those clocks may be needed before platform-driver probing completes.

## Dependencies

- Samsung clock framework macros and data structures from `clk.h`.
- Shared arm64 CMU helper functions from `clk-exynos-arm64.h`.
- DT bindings from `<dt-bindings/clock/axis,artpec9-clk.h>`, which define all numeric clock IDs referenced by `CMU_*_NR_CLK`.
- Linux platform-driver, OF, and clock-provider infrastructure.

## Integration Points

- Device tree compatibles:
  - `axis,artpec9-cmu-cmu`
  - `axis,artpec9-cmu-bus`
  - `axis,artpec9-cmu-core`
  - `axis,artpec9-cmu-cpucl`
  - `axis,artpec9-cmu-fsys0`
  - `axis,artpec9-cmu-fsys1`
  - `axis,artpec9-cmu-peri`
  - `axis,artpec9-cmu-imem` via `CLK_OF_DECLARE`
- The file exports clock-provider names consumed by other domains in the same file, such as `fout_pll_fsys1`, `dout_clkcmu_*`, and CPUCL switch/user clocks.
- ARTPEC-9 relies more heavily than ARTPEC-8 on inter-domain parent reuse. Several top-level muxes name `mout_clk_pll_fsys1` or `fout_pll_fsys1` directly, so registration order and name consistency matter.
- Critical-gate annotations keep CPU, UART, MMU/TBU, PCIe, USB, and I3C support clocks from being shut off by generic unused-clock handling.

## Risks

- This file is even more dependent on string-based parent references than a pure tree built from explicit handles. Parent-name typos are easy to introduce and hard to detect until runtime.
- Rate tables for CPUCL and FSYS1 PLLs constrain legal rates. If software expects unsupported intermediate frequencies, set-rate failures will surface outside this file.
- The split FSYS0/FSYS1 model means peripherals can depend on clocks from a different domain than their register block suggests; incorrect documentation or assumptions can lead to debugging mistakes.
- CPU cluster clocks are described here, but transition mechanics live elsewhere. Any mismatch between these clock names/parents and the CPU-clock helper's expectations will show up during DVFS or cluster-parent switching.
- `CMU_*_NR_CLK` constants, as in ARTPEC-8, must track the final clock ID plus one exactly.

## Test/Build Signals

- No self-tests or runtime validation logic are embedded here; build confidence comes from successful kernel compilation and later probe/runtime behavior.
- The file uses many Samsung clock macros, multiple PLL rate-table styles, and init-section annotations; compile errors or section warnings are the primary immediate feedback.
- Runtime success signals include registration of all matched CMU providers and early IMEM provider creation.
- Because multiple domains depend on exported names from other domains, deferred-probe behavior or missing providers in device tree are realistic runtime integration signals even when compilation succeeds.
