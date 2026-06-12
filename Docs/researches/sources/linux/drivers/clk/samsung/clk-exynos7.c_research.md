# Research: sources/linux/drivers/clk/samsung/clk-exynos7.c

## Purpose

This file implements the Samsung Common Clock Framework description for Exynos7 clock management units (CMUs). Rather than covering one hardware block, it defines multiple CMU domains in one translation unit: `TOPC`, `TOP0`, `TOP1`, `CCORE`, `PERIC0`, `PERIC1`, `PERIS`, `FSYS0`, `FSYS1`, `MSCL`, and `AUD`. Its job is to describe each domain's PLLs, muxes, dividers, gates, and register save/restore lists so the generic Samsung clock code can register them from device tree during early boot.

## Important APIs And Data Structures

- `struct samsung_cmu_info`: The central per-domain descriptor. Each CMU block fills one instance with arrays for PLLs, muxes, dividers, gates, fixed-factor clocks, register offsets, and the clock ID space size.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_factor_clock`: Static tables that encode the hardware topology.
- Macro families from `clk.h`: `PLL(...)`, `MUX(...)`, `DIV(...)`, `GATE(...)`, `FFACTOR(...)`, and `PNAME(...)` are the declarative layer that converts raw register definitions into CCF clock providers.
- `samsung_cmu_register_one(np, &cmu_info)`: The generic registration entrypoint used by every init function in this file.
- `CLK_OF_DECLARE(...)`: Binds each init routine directly to a device-tree compatible string so registration happens during early OF clock setup.
- Clock ID headers from `<dt-bindings/clock/exynos7-clk.h>`: Provide stable numeric IDs such as `TOPC_NR_CLK`, `ACLK_CCORE_133`, `CLK_SCLK_MMC0`, and similar exported names consumed by DT clients.

## Control Flow

The file is almost entirely declarative. The runtime path is repeated per CMU domain:

1. Register offsets are declared for the domain.
2. Parent-name arrays (`PNAME`) express legal upstream choices.
3. Clock tables describe PLL roots, then intermediate mux/divider stages, then leaf gate clocks.
4. A `struct samsung_cmu_info` aggregates those tables plus the register list to preserve.
5. A tiny `__init` function calls `samsung_cmu_register_one`.
6. `CLK_OF_DECLARE` ties the init routine to the matching DT compatible.

The dataflow is hierarchical. `TOPC` builds the primary PLL outputs and shared distributed clocks like `sclk_bus0_pll_a/b`, `sclk_cc_pll_a/b`, and `sclk_mfc_pll_a/b`. `TOP0` and `TOP1` then consume those distributed outputs, apply more muxing/division, and expose clocks toward peripheral and FSYS domains. Leaf CMUs such as `PERIC0`, `PERIC1`, `PERIS`, `FSYS0`, `FSYS1`, `MSCL`, and `AUD` mostly select between `fin_pll` and an upstream clock exported by a top-level CMU, then gate clocks for individual IPs.

Notable domain-level flow:

- `TOPC` is the true source domain, hosting multiple PLLs including a rate-table-backed audio PLL (`pll_1460x` with `pll1460x_24mhz_tbl`).
- `TOP0` and `TOP1` split downstream distribution between peripheral-style clocks and FSYS clocks, using both user muxes and half-rate fixed-factor derivatives.
- `CCORE` is minimal and only exposes an always-available RTC-facing bus clock path.
- `PERIC0` and `PERIC1` gate UART, SPI, HSI2C, ADC, PWM, I2S, PCM, and SPDIF clocks.
- `FSYS0` and `FSYS1` gate USB, MMC, and UFS-related clocks, including PHY/user selections.
- `MSCL` and `AUD` define multimedia and audio-specific local trees.

## Dependencies

- Linux CCF core through `<linux/clk-provider.h>`.
- Samsung clock helper layer in `clk.h`, which supplies the declarative macros and registration helper.
- Device-tree clock ID ABI in `<dt-bindings/clock/exynos7-clk.h>`.
- The rest of the Samsung clock framework, especially `samsung_cmu_register_one`, PLL implementations like `pll_1451x`, `pll_1452x`, `pll_1460x`, and common save/restore behavior for `clk_regs`.

There are also strong intra-file dependencies between CMU domains through clock names. For example, `TOP0` depends on names exported by `TOPC`, `PERIC1` depends on `sclk_uart*` and `sclk_spi*` generated upstream, and `FSYS1` depends on `sclk_mmc*` and UFS-related outputs produced earlier in the graph.

## Integration Points

- Device tree compatibles:
  - `samsung,exynos7-clock-topc`
  - `samsung,exynos7-clock-top0`
  - `samsung,exynos7-clock-top1`
  - `samsung,exynos7-clock-ccore`
  - `samsung,exynos7-clock-peric0`
  - `samsung,exynos7-clock-peric1`
  - `samsung,exynos7-clock-peris`
  - `samsung,exynos7-clock-fsys0`
  - `samsung,exynos7-clock-fsys1`
  - `samsung,exynos7-clock-mscl`
  - `samsung,exynos7-clock-aud`
- Consumers elsewhere in the kernel reference the exported clock IDs from the dt-bindings header or the named clocks in DT `clocks`/`clock-names` properties.
- Suspend/resume integration is implicit through each domain's `clk_regs` array, which tells the Samsung clock layer which registers matter for state restoration.
- Early boot integration is important here because registration is done entirely via `CLK_OF_DECLARE`, not a normal platform driver.

## Risks

- Cross-domain name coupling is fragile. A typo in any parent clock string can silently disconnect a downstream domain because the graph is assembled by name.
- `TOPC`, `TOP0`, and `TOP1` are ordering-sensitive in practice because they export intermediate clocks that later domains consume. The early OF registration model depends on DT enumeration and the generic clock framework resolving providers correctly.
- Some clocks are declared with ID `0`, meaning they are internal-only names rather than public dt-binding IDs. That is normal, but it makes the public/private boundary easy to misunderstand during maintenance.
- Critical infrastructure clocks are selectively marked with flags such as `CLK_IS_CRITICAL`; incorrect flagging could break boot or suspend by gating required clocks.
- Register-offset tables are handwritten and long. Any offset mismatch would program the wrong hardware bitfield with little local validation.
- The audio and FSYS domains include PHY/external-clock style parents (`ioclk_*`, `phyclk_*`, `fin_pll_26m`), so bring-up depends on external providers existing with exactly matching names.

## Test/Build Signals

- Build signals:
  - The file is a static declarative clock description with no unusual control logic, so successful kernel compilation mainly validates macro usage, symbol existence, and clock ID/header consistency.
  - Inclusion of `<dt-bindings/clock/exynos7-clk.h>` means enum drift between the file and the header would surface at compile time where IDs are referenced.
- Runtime signals:
  - Successful boot requires all `CLK_OF_DECLARE` compatibles to match DT nodes and register without unresolved parent clocks.
  - UART, MMC, USB, UFS, I2S/PCM/SPDIF, and multimedia subsystems are the practical smoke tests because they consume many of the leaf gates defined here.
  - Suspend/resume of affected domains is a secondary signal because the file explicitly enumerates registers for preservation.
- There are no unit tests in the file itself; validation is integration-oriented through kernel boot logs, `clk_summary`, and peripheral functionality.
