# Research: sources/linux/drivers/clk/qcom/camcc-sm8650.c

## Purpose
This file implements the Qualcomm camera clock controller driver for the SM8650 platform. Its job is to describe the camera clock tree in a form the Linux common clock framework can register: PLLs, root clock generators, leaf branch clocks, reset lines, and camera power domains. The driver is almost entirely declarative. It encodes register offsets, legal parent relationships, supported frequencies, and power-domain topology, then hands that description to `qcom_cc_probe()` for registration.

The SM8650 variant is one of the larger camera clock controllers in this subset. It exposes a broad camera pipeline covering BPS, multiple IFE blocks, IPE, SBI, and three SFE blocks, plus the Titan top domain that parents several downstream GDSCs. It also marks a small set of CBCR registers as critical so the infrastructure clocks needed for controller bring-up remain enabled.

## Important APIs/Data Structures
The core objects are Qualcomm clock-controller building blocks:

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define eleven PLLs and their even/odd post-dividers. The file mixes Lucid OLE PLLs with one Rivian EVO PLL, each backed by platform-specific `alpha_pll_config` tables and VCO ranges.
- `struct parent_map` and `struct clk_parent_data` arrays define mux selections for each RCG family. These maps are the translation layer between parent indices in hardware and the CCF parent handles used by the driver.
- `struct freq_tbl` tables encode valid rates for each source clock. Each `struct clk_rcg2` instance points at one of these tables and a parent map to implement programmable root clocks such as BPS, IFEs, SFEs, MCLKs, CSI timers, JPEG, and debug clocks.
- `struct clk_branch` instances model leaf gate clocks and bus clocks. These are the consumer-facing clocks most camera blocks request.
- `struct gdsc` instances describe the camera power domains. `cam_cc_titan_top_gdsc` is the top-level domain, and subordinate domains such as `cam_cc_bps_gdsc`, `cam_cc_ife_*_gdsc`, `cam_cc_ipe_0_gdsc`, `cam_cc_sbi_gdsc`, and `cam_cc_sfe_*_gdsc` attach beneath it.
- `struct qcom_reset_map` provides reset register offsets for BPS, IFEs, IPE, SBI, SFE blocks, ICP, QDSS debug, and the driver wrapper.
- `cam_cc_sm8650_clocks[]`, `cam_cc_sm8650_gdscs[]`, `cam_cc_sm8650_resets[]`, `cam_cc_sm8650_plls[]`, and `cam_cc_sm8650_critical_cbcrs[]` are the master registration tables consumed by `struct qcom_cc_desc` and `struct qcom_cc_driver_data`.
- `struct regmap_config`, `struct qcom_cc_driver_data`, and `struct qcom_cc_desc` are the final descriptor objects passed to the common Qualcomm probe path.

The file relies heavily on CCF ops from the included Qualcomm helpers, especially `clk_alpha_pll_*_ops`, `clk_alpha_pll_postdiv_*_ops`, `clk_rcg2_shared_ops`, and `clk_branch2_ops`.

## Control Flow
Control flow is simple and front-loaded into static initialization:

1. The file declares parent enums and VCO ranges, then describes each PLL and post-divider with fixed register offsets.
2. It defines parent maps and per-clock frequency tables for every programmable source.
3. It instantiates `clk_rcg2` roots and `clk_branch` leaves that form the camera clock tree.
4. It declares GDSCs, reset maps, clock registration arrays, the critical CBCR list, and the regmap/driver descriptor objects.
5. At runtime, the platform driver matches `"qcom,sm8650-camcc"` from device tree and calls `cam_cc_sm8650_probe()`.
6. `cam_cc_sm8650_probe()` immediately delegates to `qcom_cc_probe(pdev, &cam_cc_sm8650_desc)`, which performs the actual regmap setup, PLL registration, clock registration, reset registration, and GDSC exposure.

After probe, most runtime behavior is driven indirectly by camera consumers through the common clock framework. When a consumer enables or re-rates a clock, the selected `clk_branch`, `clk_rcg2`, or PLL ops manipulate the programmed registers using the static tables from this file.

## Dependencies
Direct dependencies visible in the file are:

- Linux clock and platform headers: `linux/clk-provider.h`, `linux/platform_device.h`, `linux/regmap.h`, `linux/module.h`, and `linux/mod_devicetable.h`.
- Device-tree clock ID definitions from `dt-bindings/clock/qcom,sm8650-camcc.h`.
- Qualcomm clock framework internals from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.

There is also an implicit dependency on the broader Qualcomm clock-controller framework. This file does not implement probe logic itself beyond forwarding to `qcom_cc_probe()`, so correct behavior depends on the helper library honoring `use_rpm = true`, registering the GDSCs, and programming the PLL families named here.

## Integration Points
Primary integration points are:

- Device tree compatibility string `"qcom,sm8650-camcc"`, which binds the platform driver.
- Clock/reset/GDSC IDs defined in `qcom,sm8650-camcc.h`, which other camera drivers use to request named resources.
- The RPM-backed Qualcomm clock framework path, indicated by `.use_rpm = true`, which means this controller participates in the Qualcomm runtime power-management model rather than being a standalone raw clock block.
- Shared infrastructure clocks recorded in `cam_cc_sm8650_critical_cbcrs[]`, which integrate this block with early bring-up and power-management expectations.
- Parent relationships to board-level inputs such as `bi_tcxo`, `bi_tcxo_ao`, and `sleep_clk`, plus internally generated PLL outputs.

The clock topology shows this file is a nexus for the camera subsystem: camera processing blocks do not hardcode register programming themselves, but instead integrate by consuming the clock IDs and power domains exported from this controller.

## Risks
The main risks are table-driven correctness risks:

- Register offsets, reset offsets, and GDSC offsets are all hardcoded. A mismatch against actual SM8650 hardware would produce silent probe success with broken runtime behavior.
- Several source clocks reuse common frequency tables or parent maps. That keeps the file compact, but it also means a mistaken shared table can affect multiple consumers at once.
- The driver mixes multiple PLL families and post-divider styles. Errors in the selected ops table or VCO range can lead to invalid rates that are difficult to diagnose from this file alone.
- Array index contracts must stay synchronized with the dt-binding header. If a clock ID is reordered or omitted, consumers can request the wrong clock even though the driver still builds.
- The critical CBCR list is small and policy-sensitive. If a required infrastructure clock is missing from that list, the camera controller can fail under low-power transitions even though manual enable paths appear correct.
- GDSC parentage is encoded manually. A broken parent-child relationship could allow sequencing mistakes between Titan top and child camera blocks.

## Test/Build Signals
This file provides no dedicated tests or self-checks. The visible validation signals are build and integration oriented:

- It is compiled as a normal kernel driver via `module_platform_driver(cam_cc_sm8650_driver)`.
- Build correctness depends on the included Qualcomm helper headers and the dt-binding header exposing every referenced ID.
- Probe success depends on `qcom_cc_probe()` accepting the descriptor and registering all clocks, resets, and GDSCs.
- Runtime smoke signals would be successful clock lookup, rate setting, enable/disable sequencing, and power-domain control by downstream camera drivers.
- The `MODULE_DEVICE_TABLE(of, ...)` entry and `MODULE_DESCRIPTION`/`MODULE_LICENSE` metadata indicate standard kernel module integration, not a standalone test harness.

In practice, the strongest evidence this file is healthy would come from successful kernel build, successful probe on SM8650 hardware, and downstream camera blocks being able to acquire clocks, deassert resets, and power their GDSCs without timeout.
