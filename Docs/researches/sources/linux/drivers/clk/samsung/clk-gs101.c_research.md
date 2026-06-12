# Research: sources/linux/drivers/clk/samsung/clk-gs101.c

## Purpose

This file describes the Google GS101 clock tree for the Samsung common clock framework integration used by the Linux kernel. It is primarily declarative: each clock management unit (CMU) domain is represented by static register lists and clock descriptor tables, and those tables are handed to shared Exynos/Samsung registration helpers. The file covers the top-level CMU plus several block-local domains such as APM, DPU, HSI0, HSI2, MISC, PERIC0, and PERIC1.

## Important APIs and Data Structures

- `struct samsung_cmu_info` is the central per-domain descriptor. Each instance aggregates arrays of mux, divider, gate, PLL, fixed, or fixed-factor clocks along with register address lists, clock ID capacity, and optional controller features such as debug gate offsets, auto clock gating, DRCG offsets, and memclk offsets.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, and `struct samsung_fixed_factor_clock` hold the clock topology entries that the common Samsung clock code consumes.
- Macros such as `PLL(...)`, `MUX(...)`, `nMUX(...)`, `DIV(...)`, `DIV_F(...)`, `GATE(...)`, `FFACTOR(...)`, and `PNAME(...)` compactly define the clock graph.
- `exynos_arm64_register_cmu()` is the runtime integration point that maps the DT node to the common Exynos/Samsung clock registration path. Every domain in this file is ultimately registered through it.
- `CLK_OF_DECLARE(...)` is used for early registration of `google,gs101-cmu-top` and `google,gs101-cmu-misc`, which indicates these domains must exist before normal platform-driver probing.
- `of_device_get_match_data()` and the `gs101_cmu_of_match` table select the right `samsung_cmu_info` for platform-driven domains.
- Clock IDs come from `dt-bindings/clock/google,gs101.h`, and the `CLKS_NR_*` constants are defined as “last ID + 1” sentinels to size each domain’s namespace.

## Control Flow

The file is organized by CMU domain. For each domain it declares register offsets, then an array of register addresses that should be managed, then parent-name lists, then the actual clock descriptors, and finally one `samsung_cmu_info` object.

The top-level flow has two registration modes:

- Early boot registration:
  - `gs101_cmu_top_init()` registers `top_cmu_info` through `CLK_OF_DECLARE`, so `google,gs101-cmu-top` is available before later consumers are probed.
  - `gs101_cmu_misc_init()` does the same for `google,gs101-cmu-misc`, explicitly because the MCT timer depends on it.
- Core init platform registration:
  - `core_initcall(gs101_cmu_init)` registers `gs101_cmu_driver`.
  - `gs101_cmu_probe()` reads the `struct samsung_cmu_info *` from device-tree match data and passes it to `exynos_arm64_register_cmu()`.
  - The platform match table binds `google,gs101-cmu-apm`, `-dpu`, `-hsi0`, `-hsi2`, `-peric0`, and `-peric1`.

Within each domain, the common pattern is:

1. Define possible upstream parents with `PNAME(...)`.
2. Define muxes that pick one parent source.
3. Define dividers that derive operating rates from mux outputs.
4. Define gates that expose leaf clocks to hardware clients.
5. Package everything into `samsung_cmu_info`.

`CMU_TOP` is the root distributor. It owns the shared PLLs, many domain feed muxes, and downstream dividers and gates that produce parent clocks for other CMUs. Most non-top domains select between `oscclk` and a `dout_cmu_*` feed sourced from `CMU_TOP`, which makes the top domain the effective root for most performance-capable clocks.

## Dependencies

- Linux clock/provider and platform infrastructure:
  - `<linux/clk-provider.h>`
  - `<linux/mod_devicetable.h>`
  - `<linux/of.h>`
  - `<linux/platform_device.h>`
- GS101 DT clock IDs:
  - `<dt-bindings/clock/google,gs101.h>`
- Samsung/Exynos internal clock helpers:
  - `"clk.h"`
  - `"clk-exynos-arm64.h"`
  - `"clk-pll.h"`

The file depends heavily on the Samsung common clock helper implementation to interpret its tables; it does not perform low-level register programming directly beyond supplying offsets and metadata.

## Integration Points

- Device tree compatible strings are the external contract for each CMU. The file expects separate DT nodes using compatibles such as `google,gs101-cmu-top`, `google,gs101-cmu-misc`, `google,gs101-cmu-apm`, and so on.
- Other kernel drivers integrate through the common clock framework using the clock IDs defined in `google,gs101.h`; this file is the provider-side implementation for those IDs.
- Non-top domains consume top-domain outputs by name, for example parent sets like `{"oscclk", "dout_cmu_peric0_bus"}` or `{"oscclk", "dout_cmu_hsi2_bus"}`. That means integration correctness depends on `CMU_TOP` naming matching the child-domain parent references exactly.
- Some domains expose controller metadata for dynamic root clock gating and memory-clock handling:
  - `GS101_DRCG_EN_OFFSET`
  - `GS101_MEMCLK_OFFSET`
  - `GS101_GATE_DBG_OFFSET`
  These are passed through `samsung_cmu_info` so shared clock code can manage domain-specific power/clock features.
- `MISC` and `TOP` are early dependencies for the rest of the system. `MISC` is specifically noted as needed for the MCT timer, and `TOP` feeds many later clock parents.

## Risks

- The file is table-driven and very large, so silent copy/paste mistakes are a real maintenance hazard. Two suspicious examples are visible in the source:
  - `CLK_GOUT_CMU_PDP_VRA` uses `CLK_CON_GAT_GATE_CLKCMU_PDP_BUS` instead of a distinct VRA gate register, which may be intentional shared gating or may be a bad register mapping ([sources/linux/drivers/clk/samsung/clk-gs101.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/samsung/clk-gs101.c:1399)).
  - `peric0_clk_regs[]` lists `CLK_CON_DIV_DIV_CLK_PERIC0_USI6_USI` twice and skips `CLK_CON_DIV_DIV_CLK_PERIC0_USI7_USI`, which suggests the register-save/restore list may be incomplete or duplicated ([sources/linux/drivers/clk/samsung/clk-gs101.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/samsung/clk-gs101.c:3923)).
- Correctness depends on the `CLKS_NR_*` constants staying synchronized with `google,gs101.h`. The file documents this explicitly with “last clock ID + 1” comments; drift would mis-size registration tables or leave IDs unaddressable.
- Early boot dependencies are fragile. If `TOP` or `MISC` registration ordering changes, downstream domains or the MCT timer can fail before the normal platform-driver path runs.
- Many leaf gates carry flags such as `CLK_IS_CRITICAL`, `CLK_IGNORE_UNUSED`, or `CLK_SET_RATE_PARENT`. Mislabeling any of these can cause boot hangs, unexpected gating of live hardware, or unintended parent-rate propagation.
- Parent selection is string-based at declaration time. Renaming a clock in one domain without updating child-domain `PNAME(...)` lists can break cross-domain integration without obvious compile-time protection.

## Test/Build Signals

- Build signals:
  - The file is a normal kernel C source and should be validated by compiling the Samsung clock driver subset for ARM64 GS101 configurations.
  - The main static safety signal is whether all clock IDs, parent names, and macro invocations compile cleanly against the Samsung clock helper headers and `google,gs101.h`.
- Runtime/boot signals:
  - Successful early registration of `google,gs101-cmu-top` and `google,gs101-cmu-misc` is necessary for later domain probing and MCT timer availability ([sources/linux/drivers/clk/samsung/clk-gs101.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/samsung/clk-gs101.c:1452), [sources/linux/drivers/clk/samsung/clk-gs101.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/samsung/clk-gs101.c:3754)).
  - Successful platform probing requires DT nodes whose compatibles match `gs101_cmu_of_match`; otherwise only the early domains are registered ([sources/linux/drivers/clk/samsung/clk-gs101.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/samsung/clk-gs101.c:4722)).
  - Functional verification would come from consumers of UART, I3C, USB, PCIe, UFS, timer, and peripheral clocks operating correctly after boot, especially in APM/HSI/PERIC domains where many gates and propagated rates are defined.
- There are no self-tests in this file. Validation is mainly compile-time plus board boot/runtime behavior through the common clock framework.
