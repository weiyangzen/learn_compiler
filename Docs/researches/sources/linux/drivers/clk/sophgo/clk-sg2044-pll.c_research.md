# Research: sources/linux/drivers/clk/sophgo/clk-sg2044-pll.c

## Purpose
Implements the SG2044 PLL clock-controller driver using regmap/syscon-backed register access, including rate search, VCO selection, update sequencing, and provider registration.

## Important APIs/Data Structures
- `struct sg2044_pll_limit` and `struct sg2044_pll_internal` describe legal ranges and register topology.
- `struct sg2044_clk_common`, `struct sg2044_pll`, `struct sg2044_pll_desc_data`, and `struct sg2044_pll_ctrl` organize per-clock and provider state.
- Key helpers:
  - `sg2044_pll_calc_vco_rate()`
  - `sg2044_pll_calc_rate()`
  - `sg2044_compute_pll_setting()`
  - `sg2044_pll_poll_update()`
  - `sg2044_pll_update_vcosel()`
- Uses generated static PLL objects via `DEFINE_SG2044_PLL` and `_RO`.

## Control Flow
The driver gets its `regmap` from the parent device node rather than mapping registers directly. Probe retrieves descriptor data from the platform ID table, allocates a onecell provider, initializes a shared lock, stamps each PLL object with the regmap and syscon offset, registers the clocks, and exposes the provider. Runtime rate changes compute the closest valid divider tuple, derive the required VCO band, disable the PLL output, update VCO selection and high-control fields with calibration/update bits set, then re-enable and poll for lock/update completion.

## Dependencies
- Requires `MFD_SYSCON` and `REGMAP_MMIO`, reflected in Kconfig.
- Uses `device_node_to_regmap()` to access parent syscon space.
- Depends on DT binding IDs from `sophgo,sg2044-pll.h`.

## Integration Points
- Registered as platform driver `sg2044-pll` via platform-device IDs, not OF match data.
- Exposes upstream PLL clocks that the SG2044 common clock controller consumes by firmware name.
- Shares naming and limits with the broader SG2044 clock stack.

## Risks
- Rate programming uses parent syscon offsets; a mismatch between child platform device layout and parent regmap mapping breaks all access.
- The current snapshot shows several code-quality anomalies, including duplicated function signature text and a duplicated PLL common entry, which are important review signals even if later revisions fix them.
- Many PLL outputs are marked critical or read-only, so mistakes in mutability policy can affect boot-critical clocks.

## Test/Build Signals
- Build signal: standalone platform driver under `CONFIG_CLK_SOPHGO_SG2044_PLL`.
- Runtime signals: `dev_err_probe()` on regmap/match failures and warnings on failed PLL lock polling.
- No direct tests are present; validation relies on provider creation and stable PLL rates on SG2044 platforms.
