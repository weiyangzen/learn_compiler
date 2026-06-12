# Research: sources/linux/include/dt-bindings/clock/mt8135-clk.h

**Purpose:** Defines MediaTek MT8135 clock IDs for top clock generation, AP mixed PLLs, infrastructure, and peripheral systems.

**Important APIs/data structures:** The header exports `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_INFRA_*`, and `CLK_PERI_*` constants. It includes IDs for PLL-derived rates, muxes, USB, HDMI, MSDC, PWM, UART, SPI, I2C, audio, and peripheral wrappers.

**Control flow:** There is no executable path. The numeric constants are used by compiled DTBs and clock drivers.

**Dependencies:** It has no includes and uses `_DT_BINDINGS_CLK_MT8135_H`.

**Integration points:** It connects MT8135 top-level clocks, PLLs, infrastructure gates, and peripheral buses to device-tree consumers.

**Risks:** Several `CLK_TOP_*` IDs start at `1`, preserving historic numbering. The general names and older binding style require care when aligning driver arrays to the exact numeric values.

**Test/build signals:** MT8135 DTB compilation and provider table coverage through `CLK_*_NR_CLK` markers are the expected checks.
