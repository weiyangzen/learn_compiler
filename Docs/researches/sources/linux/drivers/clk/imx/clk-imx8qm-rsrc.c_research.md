# Research: sources/linux/drivers/clk/imx/clk-imx8qm-rsrc.c

**Purpose**
- Defines the whitelist of SCU-owned clock resources that the i.MX8QM clock stack is allowed to instantiate.
- Exports that whitelist as `imx_clk_scu_rsrc_imx8qm` for use by the SCU clock core.

**Important APIs/Data Structures**
- The core artifact is the sorted `imx8qm_clk_scu_rsrc_table[]` array of `IMX_SC_R_*` resource IDs.
- The exported `struct imx_clk_scu_rsrc_table imx_clk_scu_rsrc_imx8qm` packages the pointer and element count.

**Control Flow**
- There is no executable control flow in this file.
- At runtime, `clk-scu.c` consumes this table through `bsearch()` in `imx_scu_clk_is_valid()` to reject unsupported SCU resource IDs.

**Dependencies**
- Depends on `dt-bindings/firmware/imx/rsrc.h` for the resource identifiers.
- Depends on `clk-scu.h` for the `imx_clk_scu_rsrc_table` type.

**Integration Points**
- Selected by the i.MX8QXP/QM family driver in `clk-imx8qxp.c` through match data for `fsl,imx8qm-clk`.
- Indirectly constrains which clocks `imx_clk_scu_alloc_dev()` and `__imx_clk_gpr_scu()` will expose.

**Risks**
- The array must remain sorted; the file comment is operationally important because lookup uses binary search.
- Missing or stale resource IDs cause clocks to disappear silently at registration time rather than failing later in a more obvious way.

**Test/Build Signals**
- Build validation is minimal because this file is data-only.
- The strongest runtime signal is whether SCU-backed clocks for listed i.MX8QM resources successfully register while unlisted resources are rejected.
