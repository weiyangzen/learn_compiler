# Research: sources/linux/drivers/clk/imx/clk-scu.c

**Purpose**
- Implements the shared SCU-backed clock core used by i.MX8 SCFW-based platforms.
- Bridges Linux CCF operations to SCU RPC calls for rate, parent, and enable control, and also provides SCU GPR-backed mux/divider/gate clocks.

**Important APIs/Data Structures**
- `struct clk_scu` represents one firmware-owned clock and caches parent/rate/enable state for suspend and resume.
- `struct imx_scu_clk_node` is the registry node stored in `imx_scu_clks[IMX_SC_R_LAST]`, linking clock names, resource IDs, types, parents, and registered `clk_hw` objects.
- Several packed SCU RPC message structs model the PM service protocol for get/set rate, get/set parent, and enable requests.
- `struct clk_gpr_scu` models clocks controlled through SCU misc-control GPRs rather than the PM clock API.

**Control Flow**
- `imx_clk_scu_init()` acquires the SCU IPC handle, initializes the per-resource lists, records the resource whitelist, and locates the SCU power-domain node.
- `imx_clk_scu_alloc_dev()` validates resource legality and ownership, creates a synthetic platform device per clock, attaches the matching power domain, and lets the internal `imx-scu-clk` driver probe it.
- The probe registers the actual `clk_hw`, enables runtime PM for non-CPU resources, and inserts the clock into `imx_scu_clks`.
- Clock operations translate CCF callbacks into SCU RPC calls; CPU rate changes are special-cased through an ARM SMC to trusted firmware.
- Suspend/resume snapshots parent, rate, and enable state for non-CPU clocks and restores them after power-domain cycling.

**Dependencies**
- Depends on SCU IPC and resource-management APIs, `arm_smccc`, runtime PM, generic power domains, and the Linux clock framework.
- Uses resource whitelists from files such as `clk-imx8qxp-rsrc.c`.

**Integration Points**
- This is the foundational backend for `clk-imx8qxp.c` and related SCFW-based drivers.
- Exposes DT clock lookups through `imx_scu_of_clk_src_get()` and also supports GPR-backed helper clocks through `__imx_clk_gpr_scu()`.

**Risks**
- The design assumes SCU firmware ownership and behavior remain stable; firmware changes can invalidate parent indexes, rate policies, or resource ownership checks.
- `imx_clk_scu_alloc_dev()` returns `NULL` on success for backward compatibility, which is unusual and easy to misuse by new callers.
- Correct suspend/resume behavior depends on cached state matching post-power-domain hardware behavior, especially for clocks with bypass or special firmware handling.

**Test/Build Signals**
- Build integration spans both exported helper functions and the internal `imx-scu-clk` platform driver registered by `imx_clk_scu_module_init()`.
- Runtime signals are successful SCU RPC transactions, successful provider lookups, and correct state restoration across system suspend.
