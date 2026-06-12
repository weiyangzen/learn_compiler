# Research: sources/linux/drivers/clk/samsung/clk-exynos2200.c

## Purpose
This file provides Common Clock Framework support for the Samsung Exynos2200 SoC by describing multiple CMU domains as static clock topology data and registering those domains with the Samsung arm64 clock helpers. It covers the early top-level and always-on domains (`TOP`, `ALIVE`, `PERIS`) plus additional peripheral domains (`CMGP`, `HSI0`, `PERIC0`, `PERIC1`, `PERIC2`, `UFS`, `VTS`).

## Important APIs/Data Structures
- `struct samsung_cmu_info`: The central descriptor for each CMU domain. Each instance points at that domain's PLL, mux, divider, fixed-rate, and fixed-factor tables, the exposed clock-ID count, and the list of registers that may need save/restore handling.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_fixed_rate_clock`, `struct samsung_fixed_factor_clock`: Static tables used by Samsung clock helpers to instantiate clocks.
- `PNAME(...)`: Parent-name arrays defining the selectable upstream sources for muxes. These arrays encode the topology between oscillators, shared PLL outputs, and domain-local outputs.
- `exynos_arm64_register_cmu(dev, np, info)`: Registration helper used for all Exynos2200 domains. It consumes a `samsung_cmu_info` descriptor and binds the clock provider to a device-tree node.
- `CLK_OF_DECLARE(...)`: Used for early boot registration of `TOP`, `ALIVE`, and `PERIS`, indicating that these domains must exist before normal platform-driver probing.
- `platform_driver`, `of_device_id`, `of_device_get_match_data()`: Used for the non-early domains so the same probe path can dispatch on the matched CMU descriptor.
- Clock-ID count macros such as `CLKS_NR_TOP` and `CLKS_NR_VTS`: These are derived from the last binding ID plus one and define the size of each domain's clock namespace.

## Control Flow
The file is almost entirely declarative. Each CMU section follows the same pattern:

1. Register offsets are defined for that hardware block.
2. A `*_clk_regs[]` array enumerates registers that the framework should know about.
3. Parent arrays (`PNAME`) define source selection options.
4. Static clock tables describe muxes, dividers, PLLs, and fixed clocks.
5. A `*_cmu_info` object aggregates those tables into one registration payload.

Initialization then splits into two paths:

- Early domains:
  - `exynos2200_cmu_top_init()`
  - `exynos2200_cmu_alive_init()`
  - `exynos2200_cmu_peris_init()`
  These are wired through `CLK_OF_DECLARE`, so the kernel registers them during device-tree clock-provider discovery. Comments in the file make the dependency order explicit: `TOP` feeds other early domains, `ALIVE` feeds additional early domains, and `PERIS` is needed for GIC and MCT.

- Later platform-driver domains:
  - `exynos2200_cmu_probe()` calls `of_device_get_match_data()` to retrieve the correct `samsung_cmu_info` for the bound compatible string, then passes it to `exynos_arm64_register_cmu()`.
  - `exynos2200_cmu_of_match[]` maps compatible strings for `CMGP`, `HSI0`, `PERIC0`, `PERIC1`, `PERIC2`, `UFS`, and `VTS` to their descriptors.
  - `exynos2200_cmu_init()` registers the platform driver with `core_initcall()`.

Within each domain, clocks are constructed as parent-selection muxes followed by dividers and, where needed, fixed-rate or fixed-factor outputs. The `TOP` domain is the root for many downstream domains because it defines the PLL outputs and shared divided clocks consumed by later sections. `ALIVE` also acts as a supplier to secondary domains such as `CMGP` and `VTS`.

## Dependencies
- Linux clock framework headers:
  - `linux/clk-provider.h`
  - Samsung local helpers from `clk.h` and `clk-exynos-arm64.h`
- Device-tree bindings:
  - `dt-bindings/clock/samsung,exynos2200-cmu.h`
  The IDs from this binding drive `CLKS_NR_*` sizing and the table entries' exported identifiers.
- Device-tree infrastructure and platform bus:
  - `linux/of.h`
  - `linux/platform_device.h`
  - `linux/mod_devicetable.h`
- External parent clocks:
  - `oscclk`, `rtcclk`, and several domain-crossing names such as `dout_cmu_*`, `dout_alive_*`, and fixed-rate inputs like `dmic_clk*_in`
  These must exist in the wider system clock graph for the mux parent names to resolve.

## Integration Points
- Device tree compatible strings are the primary integration contract:
  - `samsung,exynos2200-cmu-top`
  - `samsung,exynos2200-cmu-alive`
  - `samsung,exynos2200-cmu-peris`
  - `samsung,exynos2200-cmu-cmgp`
  - `samsung,exynos2200-cmu-hsi0`
  - `samsung,exynos2200-cmu-peric0`
  - `samsung,exynos2200-cmu-peric1`
  - `samsung,exynos2200-cmu-peric2`
  - `samsung,exynos2200-cmu-ufs`
  - `samsung,exynos2200-cmu-vts`
- Inter-domain clock naming is significant. Later CMUs consume outputs produced by `TOP` or `ALIVE` via string-based parent names such as `dout_cmu_hsi0_noc`, `dout_alive_cmgp_peri`, and `dout_cmu_vts_dmic`.
- Consumers elsewhere in the kernel rely on the bound clock IDs exported through the dt-binding header. If IDs drift from the tables, device-tree consumers will request the wrong clocks.
- The `clk_name` field is used selectively in several descriptors (`"noc"` or `"dmic"`), indicating that some domains expose a preferred provider clock name to downstream consumers.

## Risks
- The file is table-heavy and manually synchronized with hardware documentation. Off-by-one errors in register offsets, mux bit widths, or parent ordering would silently produce wrong rates or wrong source selection.
- `CLKS_NR_*` macros depend on the comment contract that they equal the last clock ID plus one. If the binding header changes without updating these macros, the provider can under-allocate or misindex clocks.
- Cross-domain parent names are string-based. Renaming one producer clock without updating all consumers would break registration or produce unresolved parent links.
- Early-boot dependency handling is partly encoded by registration style (`CLK_OF_DECLARE`) and comments rather than an explicit dependency graph. Moving a domain between early and late registration could regress boot if prerequisite suppliers are not yet available.
- Some domains, especially `TOP`, centralize many shared sources. A mistake there propagates into multiple downstream domains.
- The file does not include explicit runtime validation logic. Most failures would surface only as registration errors, wrong frequencies, or peripheral malfunction under use.

## Test/Build Signals
- Build signal:
  - The file is a normal Linux clock driver translation unit; successful compilation requires the Samsung clock helper APIs and the Exynos2200 dt-binding IDs to remain consistent.
- Boot/probe signal:
  - Early domains should register during boot through `CLK_OF_DECLARE`.
  - Non-early domains should bind through the `exynos2200-cmu` platform driver and call `exynos_arm64_register_cmu()` successfully.
- Functional signal:
  - Peripheral domains such as `UFS`, `HSI0`, `PERIC*`, and `VTS` depend on these providers. If probe or parent wiring is wrong, downstream drivers would typically fail to acquire clocks, inherit bad rates, or misbehave during I/O.
- Maintenance signal:
  - The consistent pattern across CMU sections is itself a verification aid. New domains or edits should preserve the descriptor/table/registration structure already used here.
