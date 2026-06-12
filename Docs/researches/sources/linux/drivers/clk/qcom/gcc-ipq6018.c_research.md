# Research: sources/linux/drivers/clk/qcom/gcc-ipq6018.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the IPQ6018 SoC. It models the SoC's root PLLs, derived rate generators, muxes, dividers, branch gates, and reset lines, then registers them with the common Qualcomm clock controller framework so device tree consumers can request clocks and resets by the IDs defined in the matching `dt-bindings` headers.

The driver is broad in scope: it covers application processor clocks, BLSP serial clocks, crypto, NSS/UBI networking clocks, PCIe, USB, SDCC, QPIC, QDSS, LPASS, UNIPHY, and associated reset/assert lines. The file is mostly declarative data describing hardware registers and parent/rate relationships, with a small probe routine that performs SoC-specific register setup before final registration.

## Important APIs And Data Structures
The file is built around Qualcomm clock framework objects:

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` describe root PLLs such as `gpll0_main`, `gpll2_main`, `gpll4_main`, `gpll6_main`, `ubi32_pll_main`, and `nss_crypto_pll_main`, plus read-only post-divided outputs like `gpll0`, `ubi32_pll`, and `nss_crypto_pll`.
- `struct alpha_pll_config` holds explicit programming data for the PLLs that must be configured in probe, notably `ubi32_pll_config` and `nss_crypto_pll_config`.
- `struct clk_rcg2` is the main programmable source type for most functional clocks. It is used both with ordinary frequency tables (`freq_tbl`) and with multi-source rate matching tables (`freq_multi_tbl`) for Ethernet/NSS paths.
- `struct clk_regmap_div`, `struct clk_regmap_mux`, and `struct clk_fixed_factor` model simple divider, mux, and fixed-ratio outputs such as `gpll0_out_main_div2`, `nss_port*_div_clk_src`, `pcie0_pipe_clk_src`, and `usb0_pipe_clk_src`.
- `struct clk_branch` models downstream gate clocks with halt checks and sometimes `CLK_SET_RATE_PARENT`, exposing the final consumer-visible gates like `gcc_usb0_master_clk`, `gcc_pcie0_pipe_clk`, `gcc_nss_port*_clk`, and many others.
- `struct qcom_reset_map gcc_ipq6018_resets[]` maps reset IDs to register/bit or register/bitmask definitions. The table contains both simple single-bit resets and composite bitmask resets such as PPE, EDMA, and NSS port resets.
- `struct clk_hw *gcc_ipq6018_hws[]` exposes standalone `clk_hw` objects that are not naturally represented as `clk_regmap *`, such as fixed-factor outputs.
- `struct clk_regmap *gcc_ipq6018_clks[]` is the main ID-indexed registration table that ties the binding constants to the in-file clock objects.
- `struct qcom_cc_desc gcc_ipq6018_desc` packages the clock arrays, reset map, and regmap configuration for the shared Qualcomm registration helpers.

Important framework entry points used by this file are `qcom_cc_map`, `clk_alpha_pll_configure`, and `qcom_cc_really_probe`.

## Control Flow
Most of the file executes only indirectly through the common clock framework after registration, but the explicit driver flow is:

1. `gcc_ipq6018_init()` registers `gcc_ipq6018_driver` at `core_initcall` time.
2. Device tree matching on `"qcom,gcc-ipq6018"` triggers `gcc_ipq6018_probe()`.
3. `gcc_ipq6018_probe()` calls `qcom_cc_map()` to create a `regmap` over the GCC register space described by `gcc_ipq6018_regmap_config`.
4. The probe routine applies hard-coded register workarounds before clock registration:
   - clears `SW_COLLAPSE` and sets `SW_OVERRIDE` for the USB0 and USB1 GDSCR control registers;
   - sets a workaround bit for the UBI Huayra PLL.
5. Probe programs `ubi32_pll_main` and `nss_crypto_pll_main` using `clk_alpha_pll_configure()` and the static `alpha_pll_config` tables.
6. Probe finishes with `qcom_cc_really_probe()`, which registers the clocks, resets, and `clk_hw` entries with the kernel clock and reset subsystems.

After registration, runtime control is mostly data driven:

- Rate changes on branch clocks propagate to their parents when `CLK_SET_RATE_PARENT` is set.
- `clk_rcg2_ops`, `clk_rcg2_floor_ops`, and `clk_rcg2_fm_ops` select source parents and dividers based on the associated frequency tables.
- The port 5 NSS RX/TX clocks use `freq_multi_tbl` definitions to express multiple valid parent/divider combinations for the same external Ethernet rates, which is more complex than the ordinary one-parent-per-rate RCG path.
- Pipe clocks for PCIe and USB are muxed between external PHY-provided clocks and internal fallback sources via `clk_regmap_mux_closest_ops`.

## Dependencies
The file depends on standard Linux kernel subsystems and Qualcomm clock infrastructure:

- Linux platform driver, module, OF, regmap, clk-provider, and reset-controller headers.
- Device tree binding constants from `dt-bindings/clock/qcom,gcc-ipq6018.h` and `dt-bindings/reset/qcom,gcc-ipq6018.h`.
- Local Qualcomm clock helper headers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-alpha-pll.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, and `reset.h`.

It also has implicit runtime dependencies on external clock providers named in `fw_name` parent references, including `xo`, `sleep_clk`, `bias_pll_cc_clk`, UNIPHY RX/TX clocks, PCIe PHY pipe clocks, USB3 PHY pipe clocks, and related board/PHY-supplied sources. Those providers must exist in the device tree graph for the mux/RCG relationships to resolve correctly.

## Integration Points
This driver integrates with the rest of the kernel in several ways:

- The OF match table exposes the controller under `"qcom,gcc-ipq6018"`.
- Clock consumers use the numeric IDs indexed by `gcc_ipq6018_clks[]` and `gcc_ipq6018_hws[]`, which line up with the `dt-bindings` clock header.
- Reset consumers use IDs from `gcc_ipq6018_resets[]`, including simple block resets and grouped bitmask resets for network and PHY blocks.
- Parent selection integrates with other providers by `fw_name`, especially PHY-originated line clocks for NSS/UNIPHY and pipe clocks for PCIe/USB.
- The probe-time GDSCR writes show that this file is not just a passive clock description: it also prepares USB power-domain behavior before the clock framework exposes the controller.
- The presence of LPASS, WCSS, QDSS, NSS, PCIe, USB, BLSP, and SDCC clocks means many unrelated drivers depend on this single controller being registered early and correctly.

## Risks
- The driver is heavily register-address driven. A bad offset, halt bit, or parent map entry can silently break only one peripheral path, which makes review and debugging difficult.
- Several clocks depend on external PHY clocks named by firmware strings. If the device tree wiring is absent or renamed, registration may succeed while runtime parent selection fails later.
- The probe routine contains hardware-specific workarounds with literal addresses. If those assumptions are wrong for a derivative part or revised register layout, USB or PLL behavior may break before consumers even probe.
- Some reset definitions use full bitmasks instead of single bits. These are powerful but increase the chance of broad collateral reset effects if the binding ID is misused.
- The file mixes many clock styles: alpha PLLs, post-dividers, RCG2 with ordinary tables, RCG2 with multi-frequency matching, dividers, muxes, fixed factors, and branch gates. That breadth raises maintenance risk because a local change can violate framework expectations for only one clock type.
- The registration surface is very large. Missing one entry in `gcc_ipq6018_clks[]` or `gcc_ipq6018_hws[]` would strand a defined clock object without any compiler warning.

## Test And Build Signals
Build signals visible in the file:

- It is a normal platform driver with `core_initcall` registration and `module_exit` teardown.
- Successful compilation depends on matching Qualcomm clock framework types and on the generated `dt-bindings` constants remaining aligned with the registration arrays.
- The regmap is configured for 32-bit registers, 4-byte stride, and a large `max_register` of `0x7fffc`, which matches the broad register space the file uses.

Runtime/test signals visible in the file:

- There are no in-file unit tests, self-tests, or debug assertions.
- Probe has a clear failure path for regmap mapping errors, and `qcom_cc_really_probe()` is the main registration success signal.
- Practical validation for this file is integration-oriented: successful clock lookups by downstream drivers, correct rate changes on representative peripherals, successful reset control operations, and absence of USB/NSS/PCIe bring-up failures after the probe-time workaround writes.
