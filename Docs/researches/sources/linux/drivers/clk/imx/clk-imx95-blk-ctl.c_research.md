# Research: sources/linux/drivers/clk/imx/clk-imx95-blk-ctl.c

**Purpose**
- Implements a data-driven block-control clock driver for several i.MX94/i.MX95 subsystems such as VPU, camera, LVDS, display mix, HSIO, and NETCMIX.
- Registers block-local mux, divider, and gate clocks from per-compatible metadata instead of hard-coding one probe path per subsystem.

**Important APIs/Data Structures**
- `struct imx95_blk_ctl_clk_dev_data` describes one exported clock, including type, parent list, register offset, bit position, width, and CCF flags.
- `struct imx95_blk_ctl_dev_data` groups the clock descriptors for one block and also carries runtime-PM behavior and the register offset to save across suspend.
- `struct imx95_blk_ctl` stores the mapped base, APB clock, spinlock, and a single saved register image used for PM restore.

**Control Flow**
- `imx95_bc_probe()` allocates state, maps registers, acquires and enables the APB clock, and fetches match data.
- If a compatible has no clock metadata, probe only populates child platform devices; otherwise it optionally enables runtime PM, creates one `clk_hw` per descriptor with the appropriate CCF register helper, registers the provider, and then populates children.
- PM callbacks save one control register before clocking off the APB interface and restore it on resume.

**Dependencies**
- Depends on generic `clk_hw_register_mux()`, `clk_hw_register_divider()`, and `clk_hw_register_gate()` helpers.
- Uses DT clock ID headers for i.MX94 and i.MX95 and standard runtime PM support.

**Integration Points**
- The match table ties specific compatible strings to specific metadata sets, letting a single driver service multiple block-controller IPs.
- Child nodes are probed via `devm_of_platform_populate()`, so this driver can act as both a clock provider and a parent bus/container device.

**Risks**
- PM restore only snapshots one register offset per block, so blocks with wider volatile state depend on that assumption staying true.
- Descriptor data is correctness-critical; wrong parent sets, bit widths, or offsets immediately misconfigure the block clocks.
- APB clock handling differs depending on whether runtime PM is enabled for the block, which makes the lifecycle slightly asymmetric.

**Test/Build Signals**
- Integrated through `module_platform_driver(imx95_bc_driver)` and the `imx95_bc_of_match` table.
- Runtime verification is successful APB clock enable, provider registration, child population, and state preservation across runtime/system suspend.
