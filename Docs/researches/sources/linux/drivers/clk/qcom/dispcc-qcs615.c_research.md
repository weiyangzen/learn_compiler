# Research: sources/linux/drivers/clk/qcom/dispcc-qcs615.c

## Purpose
This driver describes the display clock controller for QCS615. It exposes one local PLL, DP and DSI derived clocks, MDP/rotator/VSYNC/RSCC clocks, one display GDSC, and framework metadata for critical roots so the display subsystem can be clocked through the common Qualcomm CC infrastructure.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` with `disp_cc_pll0_config` defines a default-layout alpha PLL configured for a 576 MHz VCO point and programmed through `clk_alpha_pll_slew_ops`.
- Parent maps/data bind TCXO, GPLL0, DSI0/DSI1 PHY outputs, and DP PHY link/VCO-div clocks into the various muxes.
- `struct clk_rcg2` instances define AHB, byte, DP aux/crypto/link/pixel, ESC, MDP, pclk, rot, and vsync source clocks.
- `struct clk_regmap_div` instances represent byte and DP link dividers; the DP divider is read-only, implying hardware owns final link division.
- `struct clk_branch` entries publish the gateable clocks for MDSS, DP paths, RSCC AHB/VSYNC, and the non-GDSC AHB path.
- `struct gdsc mdss_core_gdsc` models the display core power domain with poll-based GDSCR semantics.
- `struct qcom_cc_driver_data disp_cc_qcs615_driver_data` lists local PLLs and marks `DISP_CC_XO_CLK` CBCR (`0x6054`) as critical.
- `struct qcom_cc_desc disp_cc_qcs615_desc` ties together regmap config, clocks, GDSCs, and driver data.

## Control flow
Most of the file is a static hardware description. Probe is a single call to `qcom_cc_probe()`. That means the generic helper is responsible for mapping the register space, configuring the PLLs declared in `driver_data`, honoring the critical CBCR list, registering all clocks, and exposing the single GDSC. Operational control then shifts to the common clock framework, which uses the source tables and branch gate descriptors declared here.

## Dependencies
- Qualcomm clock and power-domain helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree binding IDs from `dt-bindings/clock/qcom,qcs615-dispcc.h`.
- External parent clocks referenced by DT index: `bi_tcxo`, `gpll0`, DSI PHY outputs, and DP PHY link/VCO-div outputs.
- Shared helper `qcom_cc_probe()` for full registration.

## Integration points
- OF match compatible is `qcom,qcs615-dispcc`.
- Consumers use the clock IDs populated in `disp_cc_qcs615_clocks[]` for MDSS, DP, DSI, rotator, and RSCC functionality.
- The driver exposes one genpd-backed power domain, `mdss_core_gdsc`.
- Critical clock handling for the XO root is delegated through `driver_data` rather than ad hoc probe writes.

## Risks
- The distinction between read-only and writable divider ops is hardware-specific; using the wrong divider op can expose invalid software control or stale readback.
- The MDP and rot source tables reuse the same PLL/GPLL parents, so incorrect parent-rate propagation could affect multiple high-bandwidth consumers simultaneously.
- The driver has no file-local reset list beyond GDSC handling, so block reset coverage is either absent by design or pushed elsewhere.
- As with other table-driven drivers, an off-by-one in parent maps or a mismatched DT index would manifest as runtime display failures rather than compile errors.
- `clk_alpha_pll_slew_ops` implies rate transitions may happen by slewing; consumers assume those transitions are safe for the hardware configuration declared here.

## Test/build signals
- Build signal is successful module compilation and platform registration.
- Successful probe depends on `qcom_cc_probe()` configuring the PLL list from `driver_data` and keeping the listed critical XO CBCR enabled.
- The presence of RSCC clocks, DP clocks, and dual-DSI parent options suggests runtime validation should include both command/control paths and high-bandwidth display paths.
- No self-tests are present; the best practical signal is stable registration plus successful MDSS/DP display operation under dynamic clock requests.
