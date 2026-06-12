# Research: sources/linux/drivers/clk/imx/clk-imx8qxp-lpcg.c

**Purpose**
- Registers LPCG gate clocks for i.MX8QXP subsystems, covering both legacy hard-coded subsystem tables and the newer DT-described LPCG binding.
- Bridges subsystem-local LPCG bitfields to reusable SCU LPCG gate implementations in `clk-lpcg-scu.c`.

**Important APIs/Data Structures**
- `struct imx8qxp_lpcg_data` describes one logical LPCG output with ID, names, offset, bit position, flags, and HW autogate support.
- `struct imx8qxp_ss_lpcg` groups the per-subsystem arrays for ADMA, CONN, and LSIO.
- The new-binding path uses a fixed `IMX_LPCG_MAX_CLKS` layout and converts `clock-indices` bit offsets to array indices by dividing by four.

**Control Flow**
- `imx8qxp_lpcg_clk_probe()` first tries `imx_lpcg_parse_clks_from_dt()` for the generic `fsl,imx8qxp-lpcg` binding.
- The DT path maps the register block, enables runtime PM, creates clocks with `imx_clk_lpcg_scu_dev()`, and publishes them through `devm_of_clk_add_hw_provider()`.
- If DT parsing is not applicable, probe falls back to static subsystem tables, maps the larger subsystem region with `devm_ioremap()`, creates clocks with `imx_clk_lpcg_scu()`, and registers a onecell provider.

**Dependencies**
- Depends on `clk-scu.h`, `clk-imx8qxp-lpcg.h`, and `imx8-clock.h`.
- Uses the reusable LPCG gate implementation and its PM hooks from `clk-lpcg-scu.c`.
- Uses runtime PM because individual LPCG blocks can be autosuspended after provider registration.

**Integration Points**
- Supplies leaf gate clocks consumed by drivers in the ADMA, connectivity, and LSIO subsystems.
- The generic binding path is DT-driven, while the legacy path is tied to subsystem-compatible strings like `fsl,imx8qxp-lpcg-adma`.

**Risks**
- The DT path assumes one clock output per 4-bit slot and caps each LPCG block at eight outputs; malformed `clock-indices` values produce sparse or invalid registration.
- The legacy path intentionally avoids `devm_platform_ioremap_resource()` because LPCG regions overlap other devices; changing that behavior would break unrelated probes.
- Cleanup is partial on static-table registration failures because it mainly warns on per-clock errors rather than aborting immediately.

**Test/Build Signals**
- Build integration is through `module_platform_driver(imx8qxp_lpcg_clk_driver)` and the match table for both legacy and generic bindings.
- Runtime signals are successful clock-provider registration and correct enable/disable behavior of subsystem peripheral clocks across suspend and autosuspend.
