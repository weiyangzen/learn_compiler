# Research: sources/linux/drivers/clk/imx/clk-imx8ulp.c

**Purpose**
- Provides the main i.MX8ULP clock drivers for several distinct hardware blocks: CGC1, CGC2, PCC3, PCC4, and PCC5.
- Registers PLLs, PFDs, muxes, dividers, composite peripheral clocks, plain gates, and reset controllers for those blocks.

**Important APIs/Data Structures**
- `struct pcc_reset_dev` wraps a PCC register base and a `reset_controller_dev`, with reset offsets supplied by `pcc*_resets[]`.
- The file relies on many helper constructors from `clk.h`, especially `imx8ulp_clk_hw_composite()`, `imx_clk_hw_pllv4()`, `imx_clk_hw_pfdv2()`, and assorted gate/divider helpers.
- Part-specific parent arrays such as `pcc*_periph_*_sels`, `hifi_sels`, and `lpav_sels` encode mux topology.

**Control Flow**
- `imx8ulp_clk_probe()` dispatches entirely through `of_device_get_match_data()` to one of the five init routines.
- `imx8ulp_clk_cgc1_init()` and `imx8ulp_clk_cgc2_init()` build the upstream PLL, PFD, and bus-root portions of the tree and register onecell providers.
- `imx8ulp_clk_pcc3_init()`, `imx8ulp_clk_pcc4_init()`, and `imx8ulp_clk_pcc5_init()` build peripheral composites and gates, publish providers, and then register reset controllers for their PCC domains.

**Dependencies**
- Depends on `clk.h`, `imx8ulp-clock.h`, the Linux reset framework, and a shared `imx_ccm_lock` for register access coordination.
- Uses `imx_register_uart_clocks()` in the PCC3 path so UART console consumers can resolve the expected aliases.

**Integration Points**
- Each compatible string such as `fsl,imx8ulp-cgc1` or `fsl,imx8ulp-pcc5` gets its own provider and its own numbered clock namespace.
- The reset-controller registration ties reset handling directly to the same PCC register blocks that host the clock control bits.

**Risks**
- The file is manually enumerated and large, so ID mismatches or parent-array mistakes can miswire many clocks without obvious compile-time failures.
- Register access is shared with reset logic, making lock discipline important for correctness under concurrency.
- The code contains repeated assignments and similar near-duplicate blocks, which increases maintenance risk when the hardware definition evolves.

**Test/Build Signals**
- Integrated through `module_platform_driver(imx8ulp_clk_driver)` with match-driven per-block probe dispatch.
- Runtime verification includes successful provider registration for each compatible block, correct PLL/PFD output rates, and working reset controller behavior for PCC domains.
