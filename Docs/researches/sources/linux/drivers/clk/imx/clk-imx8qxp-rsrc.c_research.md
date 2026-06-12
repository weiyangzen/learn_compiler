# Research: sources/linux/drivers/clk/imx/clk-imx8qxp-rsrc.c

**Purpose**
- Declares the SCU resource whitelist for i.MX8QXP clock registration.
- Exports the table as `imx_clk_scu_rsrc_imx8qxp` for the generic SCU clock layer.

**Important APIs/Data Structures**
- The file centers on the sorted `imx8qxp_clk_scu_rsrc_table[]` of `IMX_SC_R_*` identifiers.
- `struct imx_clk_scu_rsrc_table imx_clk_scu_rsrc_imx8qxp` exposes the array pointer and count.

**Control Flow**
- No executable code runs here.
- The table is later consumed by `clk-scu.c` to validate resource ownership and legality before clock creation.

**Dependencies**
- Depends on `dt-bindings/firmware/imx/rsrc.h` and `clk-scu.h`.

**Integration Points**
- Selected as match data by `clk-imx8qxp.c` for `fsl,imx8qxp-clk`.
- Filters both ordinary SCU clocks and GPR-based clocks associated with the listed resources.

**Risks**
- The data must stay sorted for binary search correctness.
- If the list diverges from the actual firmware-visible resource set, clocks will be missing or spuriously rejected.

**Test/Build Signals**
- This is a data-only build artifact.
- Runtime confidence comes from correct SCU clock enumeration on i.MX8QXP systems and from rejected attempts to instantiate unsupported resources.
