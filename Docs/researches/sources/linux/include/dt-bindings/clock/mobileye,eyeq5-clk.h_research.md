# Research: sources/linux/include/dt-bindings/clock/mobileye,eyeq5-clk.h

**Purpose:** Provides clock IDs for several Mobileye clock domains, including EyeQ5 and EyeQ6 high/low-complexity related domains represented in this binding header.

**Important APIs/data structures:** EyeQ5 constants include `EQ5C_PLL_*`, `EQ5C_DIV_OSPI`, CPU child clocks, and `EQ5C_PER_*` peripheral children. The same header also defines `EQ6LC_PLL_*`, `EQ6HC_CENTRAL_*`, `EQ6HC_WEST_*`, `EQ6HC_SOUTH_*`, and `EQ6HC_ACC_*` local-domain IDs.

**Control flow:** There is no logic. The macros are provider-local integer IDs consumed by Mobileye clock drivers and device trees.

**Dependencies:** The file has no includes and is guarded by `_DT_BINDINGS_CLOCK_MOBILEYE_EYEQ5_CLK_H`.

**Integration points:** It binds CPU, peripheral, VDI, PCIe, ISP, accelerator, OSPI, UART, SPI, I2C, GPIO, eMMC, and OCC-related clocks to Mobileye SoC clock providers.

**Risks:** Multiple groups restart from zero within the same header, so using an ID with the wrong provider phandle can compile but select the wrong clock. The header name is EyeQ5-specific while it also carries EyeQ6-related groups, which can surprise maintainers.

**Test/build signals:** Build Mobileye DTBs and ensure provider-specific driver tables use the correct local namespace and table lengths.
