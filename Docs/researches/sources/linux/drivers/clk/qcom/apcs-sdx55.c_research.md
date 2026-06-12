# Research: sources/linux/drivers/clk/qcom/apcs-sdx55.c

## Purpose
This driver registers the SDX55/SDX65 APCS CPU clock mux/divider and also attaches the CPU device to its power domain. It is the CPU-facing counterpart to the A7 PLL provider.

## Important APIs/Data Structures
- `apcs_mux_clk_parent_map[]` maps logical parents `ref`, `aux`, and `pll` to hardware selector values.
- `pdata[]` describes those three parent inputs.
- `a7cc_notifier_cb()` switches the mux/divider to a safe auxiliary configuration before PLL rate changes.
- `qcom_apcs_sdx55_clk_probe()` initializes a `struct clk_regmap_mux_div`, registers the notifier, exports the clock provider, and attaches CPU0 to a PM domain.
- `qcom_apcs_sdx55_clk_remove()` reverses the notifier and PM-domain attachment.

## Control Flow
Probe fetches the parent regmap from the APCS parent device, allocates the mux/divider object, and configures its register format for offset `0x8`. It resolves the `"pll"` parent clock, registers `a7cc_notifier_cb()` on that parent, then registers the mux/divider clock and exports it through OF. After clock registration succeeds, it retrieves CPU0 with `get_cpu_device(0)` and calls `dev_pm_domain_attach()` with `PD_FLAG_ATTACH_POWER_ON`, effectively combining clock and CPU-domain bootstrap in the same driver. Remove unregisters the clock notifier and detaches the PM domain.

## Dependencies
- Qualcomm clock-regmap mux/divider helpers.
- Parent regmap and a named parent clock `"pll"`.
- CPU and PM domain frameworks via `get_cpu_device()` and `dev_pm_domain_attach()`.
- Kconfig requires `QCOM_APCS_IPC || COMPILE_TEST` and `ARM || COMPILE_TEST`.

## Integration Points
- Consumes the A7 PLL exported by `a7-pll.c`.
- Exports the `a7mux` clock for CPUfreq or other CPU-clocking consumers.
- Unusually, it also handles CPU power-domain attachment because the platform lacks a dedicated CPU driver in this path.

## Risks
- The PM-domain attachment is a cross-subsystem responsibility baked into a clock driver, so future CPU driver additions could duplicate or conflict with this behavior.
- Safe-frequency switching is hardcoded to parent index `1` and divider `2`, making the implementation sensitive to parent ordering and hardware field encoding.
- The platform driver name string contains `acps` rather than `apcs`, which is harmless if devices are created explicitly but is easy to overlook in debug output.

## Test/Build Signals
- Built by `CONFIG_QCOM_CLK_APCS_SDX55`.
- The file has explicit probe-time diagnostics through `dev_err_probe()`, which should make deferred or dependency failures visible.
- No tests are embedded; successful boot-time clock registration plus PM-domain attach is the effective validation signal.
