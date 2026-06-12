# Research: sources/linux/drivers/clk/imx/clk-scu.h

**Purpose**
- Declares the public API for the SCU clock subsystem used by SCFW-based i.MX clock drivers.
- Provides the resource-table type, exported symbols, and inline convenience wrappers for common SCU clock constructor patterns.

**Important APIs/Data Structures**
- `struct imx_clk_scu_rsrc_table` packages a sorted resource array plus element count for resource validation.
- Declares exported constructors such as `imx_clk_scu_alloc_dev()`, `__imx_clk_scu()`, `__imx_clk_lpcg_scu()`, and `__imx_clk_gpr_scu()`.
- Inline wrappers like `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_lpcg_scu()`, and `imx_clk_gate_gpr_scu()` hide the lower-level argument plumbing.

**Control Flow**
- There is no executable logic beyond the inline wrappers.
- The wrappers mostly map simple caller intent onto the more general SCU helper APIs defined in `clk-scu.c` and `clk-lpcg-scu.c`.

**Dependencies**
- Depends on `linux/firmware/imx/sci.h` and `linux/of.h`.
- Used by SoC policy files such as `clk-imx8qxp.c` and by support files that need LPCG or GPR helpers.

**Integration Points**
- This header is the narrow interface that lets SoC-specific clock-tree files express SCU clocks without embedding SCU RPC details.
- Also exposes the resource-table symbols for platform match-data selection.

**Risks**
- The convenience wrappers make the API easy to use but can hide non-obvious behavior such as ownership filtering and the unusual success-return semantics of `imx_clk_scu_alloc_dev()`.
- Because the header exposes many low-level constructor forms, new code can bypass intended policy if it mixes the wrong helper with the wrong hardware block.

**Test/Build Signals**
- Build-time signal is broad inclusion by multiple SCU-related drivers.
- Runtime validation is indirect and depends on the correctness of the implementations in `clk-scu.c` and `clk-lpcg-scu.c`.
