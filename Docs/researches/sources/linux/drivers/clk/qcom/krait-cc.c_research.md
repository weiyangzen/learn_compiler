# Research: sources/linux/drivers/clk/qcom/krait-cc.c

## Purpose
Builds the Krait CPU and L2 clock topology dynamically at probe time. Instead of registering a fixed descriptor, it synthesizes divider, secondary mux, and primary mux clocks per CPU plus one L2 clock, then reinitializes them to known rates.

## Important APIs/data structures
- `struct krait_div2_clk` and `struct krait_mux_clk` from `clk-krait.h` are instantiated by helpers `krait_add_div()`, `krait_add_sec_mux()`, and `krait_add_pri_mux()`.
- `krait_notifier_cb()` and `krait_notifier_register()` attach rate-change notifiers so muxes temporarily switch to a safe parent while HFPLL rates change.
- `krait_add_clks()` builds the full per-CPU or L2 chain from hardcoded register offsets.
- `krait_of_get()` exposes the resulting `struct clk *` array as an OF provider.

## Control flow
`krait_cc_probe()` first registers a fixed-rate `"qsb"` clock and, on non-unique-aux platforms, a fixed-factor `"acpu_aux"` clock. It allocates an array for up to four CPU clocks plus one L2 clock, then iterates `for_each_possible_cpu()` to build each CPU mux tree and builds the L2 tree with `id = -1`. It prepares/enables online CPU and L2 clocks, forces a reinit sequence by toggling each clock through an auxiliary rate and a dummy rate of `2`, restores the original rate, prints the final rates, and finally publishes the clock provider with `of_clk_add_provider()`.

## Dependencies
- Krait-specific clock implementations from `clk-krait.h`.
- CPU topology helpers such as `for_each_possible_cpu()` and `for_each_online_cpu()`.
- Parent clocks like `"gpll0_vote"` and per-CPU HFPLL outputs named through string construction.

## Integration points
- Exposes one clock per CPU plus one L2 clock through phandle indices.
- Consumes existing HFPLL clocks and auxiliary clocks named according to the per-CPU naming convention.
- Adapts behavior for v1 platforms with unique auxiliary clocks and for specific `ipq8064`/`apq8064` machine compatibilities that disable secondary-source gating.

## Risks
- The probe actively changes live CPU/L2 clocks, so this file carries significant platform bring-up risk compared with passive descriptor-based drivers.
- String-generated names and hardcoded offsets must stay synchronized with the surrounding clock topology.
- The notifier contract is subtle: incorrect `safe_sel`, `old_index`, or reparent handling can break rate changes under load.
- The driver uses non-devm `clk_register_fixed_rate`, `clk_register_fixed_factor`, and `of_clk_add_provider()` without explicit cleanup paths, relying on platform lifetime.

## Test/build signals
- Successful build requires the Krait-specific clock framework support.
- Runtime signals include the kernel `pr_info()` lines printing final L2 and CPU rates after forced reinitialization.
- Functional validation is stronger than for most files: all CPU/L2 clocks must survive live rate transitions during probe.
