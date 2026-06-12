# Research: sources/linux/drivers/memory/tegra/tegra186-emc.c

## Purpose

This file implements the external memory controller platform driver used by Tegra186-family SoCs and later compatible variants listed in its match table. Its responsibilities are to query BPMP firmware for supported EMC DVFS rates, expose debugfs rate controls, hold the BPMP reference needed by the parent memory-controller bandwidth path, and register an interconnect provider for the EMC-to-DRAM route.

## Important APIs/data structures

- `struct tegra186_emc_dvfs` stores one firmware-provided frequency and latency pair.
- `struct tegra186_emc` keeps the BPMP handle, device pointer, EMC and optional DBB clocks, DVFS table, debugfs min/max state, and `icc_provider`.
- `tegra186_emc_get_emc_dvfs_latency()` sends `MRQ_EMC_DVFS_LATENCY` to BPMP, converts firmware frequencies from kHz to Hz, initializes the clock rate range, and creates `/sys/kernel/debug/emc`.
- Debugfs operations expose `available_rates`, `min_rate`, and `max_rate`; setters validate exact firmware rates before calling `clk_set_min_rate()` or `clk_set_max_rate()`.
- `tegra186_emc_interconnect_init()` creates `TEGRA_ICC_EMC` and `TEGRA_ICC_EMEM` ICC nodes and links EMC to DRAM.
- `tegra186_emc_icc_set_bw()` is deliberately empty because bandwidth is forwarded to BPMP by the MC driver, not this EMC provider.

## Control flow

Probe allocates `struct tegra186_emc`, obtains a BPMP reference, gets the required `emc` clock and optional enabled `dbb` clock, and stores driver data. If BPMP supports `MRQ_EMC_DVFS_LATENCY`, the driver loads DVFS pairs and sets the allowed clock range. If the parent MC exists and has ICC operations, probe checks for `MRQ_BWMGR_INT`, stores BPMP state in the parent `tegra_mc`, and registers the EMC ICC provider even when the BWMGR MRQ is unsupported so later bandwidth requests fail consistently in the MC path. Remove tears down debugfs, clears `mc->bpmp`, and releases BPMP.

## Dependencies

The driver depends on Linux clock, platform, debugfs, module, and OF APIs. It uses `soc/tegra/bpmp.h` firmware messaging and shared MC declarations from `mc.h`. It assumes the parent device's driver data is a `struct tegra_mc` when ICC integration is active. The compatible table covers `"nvidia,tegra186-emc"`, `"nvidia,tegra194-emc"`, `"nvidia,tegra234-emc"`, and `"nvidia,tegra264-emc"` under architecture-specific guards.

## Integration points

Clock integration happens through the standard common clock framework; firmware-supported rates become valid debugfs rate limits. BPMP integration supplies both DVFS metadata and the BPMP handle used by the MC bandwidth manager. ICC integration exposes an EMC-to-DRAM route, while actual bandwidth programming is delegated to MC `icc_ops->aggregate` and the MC driver's BPMP request path. The platform driver uses `.sync_state = icc_sync_state` so interconnect constraints can settle after consumers bind.

## Risks

The debugfs min/max setters accept only exact DVFS rates; user-supplied near values fail with `-EINVAL`. `tegra186_emc_remove()` unconditionally dereferences the parent MC pointer to clear `mc->bpmp`, while probe only conditionally used MC state, so unusual parent binding failures deserve attention. The BPMP pointer is shared into `mc->bpmp` with a barrier, making lifetime ordering important across parent and child device removal. If firmware lacks `MRQ_EMC_DVFS_LATENCY`, debugfs rate files are not created, but the driver can still bind.

## Test/build signals

Build coverage should include the architecture guards for each compatible SoC. Runtime probe logs should show successful BPMP acquisition and, when supported, populated DVFS pairs with min/max clock range. Useful functional checks are `cat /sys/kernel/debug/emc/available_rates`, writes of exact rates to `min_rate` and `max_rate`, ICC provider registration, and bandwidth requests through MC clients. Firmware without BWMGR support should still register ICC but later reject bandwidth programming in the MC side.
