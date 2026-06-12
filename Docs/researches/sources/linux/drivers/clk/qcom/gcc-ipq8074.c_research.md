# Research: sources/linux/drivers/clk/qcom/gcc-ipq8074.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the IPQ8074 SoC. It declares the SoC's PLLs, root clock generators, branch clocks, reset lines, and USB power domains, then registers them as a single clock-controller provider matched by the `qcom,gcc-ipq8074` device tree compatible.

## Important APIs/Data Structures

- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct alpha_pll_config` model the top-level PLL sources such as `gpll0`, `gpll2`, `gpll4`, `gpll6`, `ubi32_pll`, and `nss_crypto_pll`. `gcc_ipq8074_probe()` explicitly programs the UBI32 and NSS crypto PLLs with `clk_alpha_pll_configure()`.
- `struct clk_rcg2` plus per-clock `freq_tbl` arrays define programmable root generators for buses and peripherals. Representative blocks include BLSP QUP/UART clocks, PCIe AXI/AUX clocks, SDCC, USB, system/NSS NOC, crypto, GP clocks, and the NSS/UNIPHY datapath clocks.
- `struct clk_branch` gates distribution clocks derived from RCGs or fixed parents, while `struct clk_fixed_factor` is used for simple derived sources such as `gpll0_out_main_div2`, `gpll6_out_main_div2`, and `pcnoc_clk_src`.
- `struct qcom_reset_map gcc_ipq8074_resets[]` maps both simple BCR resets and bitfield-based assert lines for PCIe, UBI, NSS, UNIPHY, PPE, and EDMA logic.
- `struct gdsc usb0_gdsc` and `usb1_gdsc`, collected in `gcc_ipq8074_gdscs[]`, expose USB power domains alongside the clocks.
- `struct qcom_cc_desc gcc_ipq8074_desc` is the aggregation object passed into the common Qualcomm clock framework. It binds together the regmap config, clock arrays, reset map, hardware clock handles, and GDSC domains.

## Control Flow

- Static initialization dominates the file. The driver builds a large catalog of parents, frequency tables, RCGs, branch gates, resets, and GDSCs that reflect the IPQ8074 GCC register map.
- When the platform device matches `qcom,gcc-ipq8074`, `gcc_ipq8074_probe()` calls `qcom_cc_map()` to create a regmap over the GCC register block.
- Probe then applies a documented software workaround by setting `BIT(26)` at register offset `0x2501c` before configuring the Huayra-based `ubi32_pll_main`.
- `clk_alpha_pll_configure()` is called for `ubi32_pll_main` and `nss_crypto_pll_main`, which means those two PLLs are not only declared statically but also actively programmed during probe.
- Final registration is delegated to `qcom_cc_really_probe(&pdev->dev, &gcc_ipq8074_desc, regmap)`, which publishes the clock provider, reset controller, and GDSCs to the rest of the kernel.
- Module lifecycle is minimal after that: `core_initcall(gcc_ipq8074_init)` registers the platform driver, and `module_exit(gcc_ipq8074_exit)` unregisters it.

## Dependencies

- Linux kernel subsystems: platform bus, OF matching, regmap, module/core init, and the common clock framework.
- Qualcomm clock helpers from local headers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-alpha-pll.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `gdsc.h`, and `reset.h`.
- Device tree binding IDs from `<dt-bindings/clock/qcom,gcc-ipq8074.h>` drive array indexing for exported clocks.
- Runtime registration helpers such as `qcom_cc_map()`, `qcom_cc_really_probe()`, and `clk_alpha_pll_configure()` come from the shared Qualcomm clock framework rather than this file.

## Integration Points

- Device tree integration is through the `qcom,gcc-ipq8074` compatible string and the clock IDs exported via `dt-bindings/clock/qcom,gcc-ipq8074.h`.
- Downstream consumers use this provider for peripheral clocks covering BLSP, PCIe, SD/eMMC, USB, crypto, NSS networking datapaths, QPIC, MDIO, and debug fabric.
- Reset consumers depend on `gcc_ipq8074_resets[]` for block resets and finer-grained assert/deassert controls, especially in PCIe, NSS, UBI, and UNIPHY paths.
- USB-related consumers also integrate through `usb0_gdsc` and `usb1_gdsc`, so this file participates in both clock and power-domain bring-up.
- Several clocks take PHY or datapath-specific parents such as PCIe pipe, USB3 pipe, and UNIPHY RX/TX sources, making the driver part of a broader cross-driver bring-up sequence with PHY providers.

## Risks

- The file is table-heavy and index-driven. Any mismatch between enum ordering, clock arrays, and dt-binding IDs would silently mis-register clocks or expose the wrong handle to consumers.
- Probe contains required hardware sequencing: the UBI32 workaround bit and explicit PLL configuration are easy places for regressions if refactored without hardware context.
- Many high-speed network and PHY-facing clocks rely on specialized parent choices such as `P_UNIPHY*`, `P_UBI32_PLL`, and `P_NSS_CRYPTO_PLL`; incorrect rate tables or parent maps would likely surface as device bring-up failures rather than obvious probe errors.
- Reset entries mix single-bit and multi-bit masks. A mistaken bitmask would affect multiple hardware blocks at once, particularly in the grouped NSS and PPE reset definitions.
- Several clocks are marked critical, so registration bugs can destabilize early boot or interconnect access instead of failing in an isolated peripheral driver.

## Test/Build Signals

- Build signal: successful compilation requires the local Qualcomm clock headers plus the `qcom,gcc-ipq8074` clock binding definitions to remain consistent with the arrays in this file.
- Probe signal: successful `qcom_cc_map()` and `qcom_cc_really_probe()` execution indicates the regmap window, descriptor contents, and registration path are structurally valid.
- Behavioral signal: working BLSP, PCIe, USB, SDCC, NSS, and crypto blocks on IPQ8074 depend on this driver exposing the expected clocks and resets.
- Power-domain signal: USB controller bring-up should implicitly validate the `usb0_gdsc` and `usb1_gdsc` registrations.
- Failure signal: regressions are likely to appear as missing clock/reset provider IDs, peripheral probe timeouts, PHY link failures, or NSS datapath instability rather than a direct compiler-visible error.
