# Research: sources/linux/drivers/clk/imx/clk-imx8ulp-sim-lpav.c

**Purpose**
- Implements the LPAV SIM clock provider for i.MX8ULP, mainly exposing HIFI-related gate clocks and acting as the parent device for related reset and mux children.
- Provides a shared spinlock/regmap environment so multiple control paths can safely touch the same SIM registers.

**Important APIs/Data Structures**
- `struct clk_imx8ulp_sim_lpav_data` stores the shared spinlock, lock flags, and a tail-allocated `clk_hw_onecell_data`.
- `struct clk_imx8ulp_sim_lpav_gate` describes each exported gate with ID, name, parent, and bit position.
- Uses `devm_clk_hw_register_gate_parent_data()` to register gates directly against parent firmware names.

**Control Flow**
- `clk_imx8ulp_sim_lpav_probe()` allocates state, initializes the shared lock, maps the MMIO region, and creates a regmap using custom lock/unlock callbacks.
- It registers the static HIFI gate set, creates an auxiliary `reset` child device, registers the clock provider, and finally calls `devm_of_platform_populate()` so child mux/reset nodes can probe.

**Dependencies**
- Depends on the auxiliary bus, regmap, and the DT binding `fsl,imx8ulp-sim-lpav`.
- Uses `imx8ulp-clock.h` IDs for clock numbering.

**Integration Points**
- Exposes clocks to DT consumers through `devm_of_clk_add_hw_provider()`.
- Supplies a parent regmap and locking environment for child reset and mux drivers created through `of_platform_populate()`.

**Risks**
- The gate driver itself does not use the regmap API, but correctness still depends on regmap and direct MMIO sharing the same lock discipline.
- If the auxiliary reset device or child population fails, the SIM block loses part of its intended functionality even if gate registration succeeds.

**Test/Build Signals**
- Integrated via `module_platform_driver(clk_imx8ulp_sim_lpav_driver)` and the `fsl,imx8ulp-sim-lpav` match table.
- Runtime signals are successful provider registration, successful child-device creation, and correct HIFI gate behavior under concurrent mux/reset activity.
