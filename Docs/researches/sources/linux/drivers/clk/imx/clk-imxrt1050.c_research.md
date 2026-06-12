# Research: sources/linux/drivers/clk/imx/clk-imxrt1050.c

**Purpose**
- Provides the CCM/anatop clock tree for the i.MXRT1050 microcontroller family.
- Builds fixed inputs, PLLv3 instances, PFDs, muxes, dividers, and gates, then publishes them as a onecell provider.

**Important APIs/Data Structures**
- Uses static parent-name arrays such as `pll_ref_sels`, `pre_periph_sels`, `usdhc_sels`, and `lcdif_sels` to define mux topology.
- Stores results in `struct clk_hw_onecell_data *clk_hw_data` and `struct clk_hw **hws`.
- Depends on generic i.MX helper constructors from `clk.h`, including `imx_clk_hw_pllv3()`, `imx_clk_hw_pfd()`, and many mux/divider/gate helpers.

**Control Flow**
- `imxrt1050_clocks_probe()` allocates the onecell table, gets the main oscillator from the local node, then finds and maps the separate `fsl,imxrt-anatop` node.
- It registers the anatop clocks first, including PLLs, bypass muxes, post-dividers, and PFD outputs.
- It then maps the CCM block, registers bus/peripheral muxes, dividers, and gates, validates the table, and publishes the provider.

**Dependencies**
- Depends on `imxrt1050-clock.h`, `clk.h`, and the presence of both a CCM node and an anatop node.
- Uses the Linux OF clock provider API and platform-resource mapping helpers.

**Integration Points**
- The provider feeds clocks to USDHC, UART, LCDIF, DMA, and other RT1050 device drivers.
- It reuses the generic PLLv3 and PFD implementations from sibling files for the anatop portion of the tree.

**Risks**
- The file mixes literal register offsets with manual parent arrays, so maintenance errors are easy to introduce.
- The `periph_sels` table still contains a `"todo"` parent placeholder, which signals incomplete modeling or a compatibility compromise.
- Because the file is the sole tree description for this SoC, any incorrect fixed-factor or mux selection propagates broadly.

**Test/Build Signals**
- Registered via `module_platform_driver(imxrt1050_clk_driver)` and matched by `fsl,imxrt1050-ccm`.
- Practical validation is successful probe plus correct operation of peripherals that consume the exported roots and gates.
