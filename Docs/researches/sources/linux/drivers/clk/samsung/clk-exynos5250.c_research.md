# Research: sources/linux/drivers/clk/samsung/clk-exynos5250.c

## Purpose
This file is the Exynos5250 top-level clock-controller driver. It defines the main PLLs, muxes, dividers, gates, CPU clock tables, suspend register lists, and one DISP1 sub-CMU descriptor, then registers the complete clock topology from the Exynos5250 CMU node during early boot.

## Important APIs/data structures
- Large register-offset macros identify CPU, TOP, GSCL, DISP1, MAU, FSYS, PERIC, memory, and power-control registers.
- `enum exynos5250_plls` indexes the PLL array `exynos5250_plls`.
- `exynos5250_clk_regs[]` is the suspend save list for the main CMU.
- Parent arrays created with `PNAME(...)` model the large mux graph, including special sources such as `mout_vpllsrc`, `mout_hdmi`, `mout_audio*`, and user versions of MPLL/BPLL.
- Declarative tables include fixed-rate, fixed-factor, mux, divider, gate, PLL, and CPU-clock definitions used by Samsung clock helpers.
- `exynos5250_disp_subcmu` is a `struct exynos5_subcmu_info` that contributes DISP1 gate clocks and suspend register handling for the separately powered display block.
- Key APIs are `samsung_clk_init()`, `samsung_clk_of_register_fixed_ext()`, `samsung_clk_register_mux()`, `samsung_clk_register_pll()`, `samsung_clk_register_fixed_rate()`, `samsung_clk_register_fixed_factor()`, `samsung_clk_register_div()`, `samsung_clk_register_gate()`, `samsung_clk_register_cpu()`, `samsung_clk_sleep_init()`, `exynos5_subcmus_init()`, and `samsung_clk_of_add_provider()`.

## Control flow
`CLK_OF_DECLARE_DRIVER(exynos5250_clk, "samsung,exynos5250-clock", exynos5250_clk_init)` makes `exynos5250_clk_init()` the boot-time entry. The function maps the CMU registers with `of_iomap()`, creates a provider context, registers external fixed clocks from the `samsung,clock-xxti` input, and installs a small PLL parent mux layer before PLL registration.

The runtime oscillator rate determines which PLL tables are attached. If `CLK_FIN_PLL` is 24 MHz, the file enables dedicated APLL and EPLL rate tables; if `CLK_MOUT_VPLLSRC` also resolves to 24 MHz, it adds the VPLL table as well. After that it registers PLLs, fixed clocks, fixed factors, all mux/divider/gate tables, and the ARM CPU clock definition.

The initializer then directly programs `PWR_CTRL1` and `PWR_CTRL2` to configure ARM clock down/up behavior around idle states. Finally it installs suspend save handling for the main register list, calls `exynos5_subcmus_init()` for the DISP1 sub-CMU descriptor, publishes the provider, and logs the resulting ARM clock rate.

## Dependencies
- Samsung clock core, CPU-clock support, and Exynos5 sub-CMU support via `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- DT bindings from `dt-bindings/clock/exynos5250.h`.
- Linux OF and MMIO helpers: `of.h`, `of_address.h`, `io.h`.
- The sub-CMU path depends on `clk-exynos5-subcmu.c` later creating child devices for the `pd_name = "DISP1"` power domain.

## Integration points
- Binds to the `samsung,exynos5250-clock` DT node.
- Consumes an external oscillator node compatible with `samsung,clock-xxti`.
- Exposes the full Exynos5250 clock provider namespace up to `CLKS_NR`.
- Publishes a DISP1 power-domain sub-CMU descriptor so display clocks behind `GATE_IP_DISP1` come up through the generic Exynos5 sub-CMU layer.
- Provides ARM CPU clock policy through `exynos5250_cpu_clks`, enabling frequency-specific divider changes.

## Risks
- This driver combines direct register writes, declarative clock tables, and a secondary power-domain clock path; failures may appear only under particular domain or idle-state transitions.
- Rate-table selection depends on runtime oscillator detection, so board misdescription can cause PLL programming mismatches.
- The DISP1 sub-CMU uses masked suspend register overrides; incorrect mask/value pairs can break display-domain re-entry.
- Manual writes to `PWR_CTRL1` and `PWR_CTRL2` bypass any abstraction layer, so semantic changes in the hardware contract would require careful auditing here.

## Test/build signals
- Build-time registration is signaled by `CLK_OF_DECLARE_DRIVER(...)`.
- Successful runtime init emits `Exynos5250: clock setup completed, armclk=%ld`.
- Suspend handling is explicitly enabled through `samsung_clk_sleep_init()`.
- There are no dedicated tests in the file; meaningful verification is boot, display-domain power management, CPU frequency transitions, and suspend/resume on Exynos5250 hardware.
