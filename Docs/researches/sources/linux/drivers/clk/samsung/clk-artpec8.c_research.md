# Research: sources/linux/drivers/clk/samsung/clk-artpec8.c

## Purpose

This file is the ARTPEC-8 SoC clock-controller description for Samsung's Common Clock Framework integration. It declares the full clock tree for multiple CMU domains, including the top-level `CMU_CMU` PLL and distribution clocks, plus subordinate `BUS`, `CORE`, `CPUCL`, `FSYS`, `IMEM`, and `PERI` domains. Its job is mostly declarative: describe register offsets, parent relationships, dividers, gates, and then bind those descriptions to device-tree compatible strings so the shared Exynos arm64 CMU code can register them.

## Important APIs and Data Structures

- `struct samsung_cmu_info`: the central descriptor for each CMU domain. Each instance points at the domain's PLL, mux, divider, gate, and fixed-clock tables plus the register list used for save/init flows.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_factor_clock`, `struct samsung_fixed_rate_clock`: declarative clock descriptors consumed by Samsung clock helpers.
- `PNAME(...)`: names parent arrays for muxes. These encode the topology of the ARTPEC-8 clock tree.
- `cmu_*_clk_regs[]`: register-offset inventories. These are not just documentation; they drive manual/restore behavior in common helpers.
- `artpec8_cmu_probe()`: pulls a `samsung_cmu_info` from match data and hands it to the shared arm64 registration helper.
- `artpec8_clk_cmu_imem_init()`: separate early-init path for the IMEM CMU via `CLK_OF_DECLARE`.

## Control Flow

At boot, `core_initcall(artpec8_cmu_init)` registers the `artpec8-cmu` platform driver. When a matching DT node probes, `artpec8_cmu_probe()` fetches the domain-specific `samsung_cmu_info` from `artpec8_cmu_of_match[]` and calls `exynos_arm64_register_cmu(dev, dev->of_node, info)`. That shared helper enables the CMU bus clock if needed, forces gate/PLL registers into the desired manual mode, and registers all clocks described by the chosen `samsung_cmu_info`.

The body of the file is organized by domain. For each CMU, the file defines register offsets, then parent-name arrays, then mux/divider/gate tables, then a `samsung_cmu_info` wrapper. `CMU_CMU` is the root distribution domain and includes the shared/audio PLLs and many top-level output dividers. Downstream domains mostly select between `fin_pll` and a `dout_clkcmu_*` feed from the root domain, then derive local bus, peripheral, or IP clocks.

`CMU_IMEM` is the exception. It is registered through `CLK_OF_DECLARE`, not the platform driver, so that always-on IMEM clocks such as MCT/TMU can exist early.

## Dependencies

- Linux CCF primitives through `<linux/clk-provider.h>` and Samsung clock helper macros from `clk.h`.
- Shared arm64 Exynos CMU support in `clk-exynos-arm64.h`, especially `exynos_arm64_register_cmu()`.
- DT clock IDs from `<dt-bindings/clock/axis,artpec8-clk.h>`. The `CMU_*_NR_CLK` constants depend on those enums remaining aligned.
- Kernel platform-driver and OF infrastructure for the driver-based domains, plus OF clock-declaration support for IMEM.

## Integration Points

- Device tree compatibles:
  - `axis,artpec8-cmu-cmu`
  - `axis,artpec8-cmu-bus`
  - `axis,artpec8-cmu-core`
  - `axis,artpec8-cmu-cpucl`
  - `axis,artpec8-cmu-fsys`
  - `axis,artpec8-cmu-peri`
  - `axis,artpec8-cmu-imem` via `CLK_OF_DECLARE`
- Upstream shared helper integration: each domain feeds into `exynos_arm64_register_cmu()`, so suspend/init/manual-gating behavior is inherited rather than implemented locally.
- Cross-domain clock naming is significant. Many mux parents are strings like `dout_clkcmu_fsys_ip` or `dout_clkcmu_cpucl_switch`; if those names drift from the provider actually registering them, consumers break silently.
- Critical clocks are marked with `CLK_IS_CRITICAL` in gate tables for UART, I2C, PCIe, USB, and CPU-cluster paths, which affects global clock-disable behavior.

## Risks

- The file is large and table-driven, so correctness depends on the register offsets, bit widths, and parent-name strings being exact. There is little local validation.
- Several domains rely on `fin_pll` fallback parents. A wrong mux default or missing root-domain clock can leave parts of the tree running from an unintended source.
- `CMU_CPUCL` and `CMU_FSYS` include critical clocks; bad gate definitions can turn boot-critical infrastructure into disableable resources.
- IMEM is initialized through a different registration path than the rest of the domains. If shared behavior changes in the platform-driver path only, IMEM can diverge.
- `CMU_*_NR_CLK` values must remain equal to the final clock ID plus one. Any mismatch corrupts onecell lookup indexing.

## Test/Build Signals

- The file is intended to compile as part of the kernel clock driver set; it has no in-file tests or assertions beyond standard macro use.
- Successful build depends on the Samsung clock macro layer understanding all descriptor forms used here, including `DIV_F`, `MUX_F`, `nMUX`, `PLL`, `FFACTOR`, and `FRATE`.
- Runtime signals are indirect: successful probe of the platform-driver domains and successful early registration of `axis,artpec8-cmu-imem`.
- The use of `__initconst`, `__refdata`, `core_initcall`, and `CLK_OF_DECLARE` indicates this file is expected to participate in early boot and init-section handling, so section-mismatch warnings are relevant build feedback.
