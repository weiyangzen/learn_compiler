# Research: sources/linux/drivers/clk/qcom/gcc-ipq806x.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the IPQ806x family, matched here through `"qcom,gcc-ipq8064"` and with explicit runtime handling for IPQ8065 variants. It describes the root PLLs, HFPLLs, rate generators, dynamic rate generators, branch gates, and reset lines that feed the SoC's serial buses, storage, PCIe, SATA, USB, Ethernet GMAC, NSS/UBI32 cores, CE5 engine, and miscellaneous interconnect/peripheral blocks.

Unlike a minimal clock driver, this file also performs a small amount of SoC bring-up logic in probe: it registers board reference clocks, chooses NSS frequency tables based on the compatible SoC, programs PLL18 static bits directly through `regmap`, sets GMAC footswitch timing registers, and then populates child platform devices from device tree.

## Important APIs And Data Structures
The main data structures are older Qualcomm clock framework objects tailored to this SoC generation:

- `struct clk_pll` represents integer/fractional PLL blocks such as `pll0`, `pll3`, `pll8`, `pll11`, `pll14`, and `pll18`. `pll18` also carries a dedicated `pll_freq_tbl` because its rates are explicitly selectable.
- `struct clk_regmap` vote clocks such as `pll0_vote`, `pll4_vote`, `pll8_vote`, and `pll14_vote` expose shared-enable control over PLL outputs.
- `struct hfpll_data` plus `struct clk_hfpll` model CPU/L2 HFPLLs (`hfpll0`, `hfpll1`, `hfpll_l2`) with min/max rates and dedicated droop/configuration registers.
- `struct clk_rcg` is used for classic single-bank root clock generators such as GSBI UART/QUP, SDC, TSIF, PCIe reference, SATA reference, USB3 master, USB3 UTMI, and USB transceiver sources.
- `struct clk_dyn_rcg` is used where the hardware supports dual-bank dynamic reprogramming. That includes GMAC core clocks, NSS TCM, UBI32 core clocks, and CE5 clocks. These objects carry paired NS/MD register sets, bank registers, per-bank M/N and pre-divider layouts, and use `clk_dyn_rcg_ops`.
- `struct clk_branch` models the final gate clocks, often with halt checking and sometimes hardware clock gating (`hwcg_reg`, `hwcg_bit`).
- `struct qcom_reset_map gcc_ipq806x_resets[]` contains the reset controller's register/bit mappings for buses, fabric paths, PCIe, USB, GMAC, NSS, and other blocks.
- `struct clk_regmap *gcc_ipq806x_clks[]` is the ID-indexed clock registration table that exports the in-file clock objects to consumers.
- `struct qcom_cc_desc gcc_ipq806x_desc` packages the clock and reset tables plus the regmap description for registration by Qualcomm helper code.

Key helper APIs used directly are `qcom_cc_register_board_clk`, `qcom_cc_probe`, `dev_get_regmap`, `regmap_update_bits`, `regmap_write`, and `of_platform_populate`.

## Control Flow
The driver’s explicit initialization path is:

1. `gcc_ipq806x_init()` registers the platform driver at `core_initcall` time.
2. A device tree node compatible with `"qcom,gcc-ipq8064"` triggers `gcc_ipq806x_probe()`.
3. Probe registers two fixed board clocks with the common clock framework: `"cxo"` from `"cxo_board"` and `"pxo"` from `"pxo_board"`, both at 25 MHz.
4. Probe checks `of_machine_is_compatible("qcom,ipq8065")` and swaps the `freq_tbl` pointers of `ubi32_core1_src_clk` and `ubi32_core2_src_clk` to either the IPQ8064 NSS table or the faster IPQ8065 NSS table.
5. Probe calls `qcom_cc_probe()` to register the GCC clocks and reset controller using `gcc_ipq806x_desc`.
6. After registration, probe retrieves the backing `regmap` with `dev_get_regmap()`.
7. Probe performs post-registration hardware programming:
   - programs static bits for PLL18 via `regmap_update_bits()` and `regmap_write()`;
   - writes GMAC footswitch sleep/wakeup values into four fixed registers.
8. Probe calls `of_platform_populate()` on the GCC node, which allows child platform devices under this node to be created.

Runtime behavior after probe is mainly delegated to the clock framework:

- `clk_pll_ops`, `clk_pll_vote_ops`, `clk_ops_hfpll`, `clk_rcg_ops`, `clk_dyn_rcg_ops`, and `clk_branch_ops` handle enable, disable, parent selection, and rate changes.
- RCG and dynamic RCG objects apply rate tables and parent maps to pick source PLLs and divider/M/N values.
- Dynamic RCGs for GMAC, NSS TCM, UBI32, and CE5 use banked register sets so rate changes can be staged and muxed cleanly.
- Final branch clocks frequently propagate requested rates up to their source object through `CLK_SET_RATE_PARENT`.

## Dependencies
This file depends on:

- Linux platform driver, module, OF, OF platform, regmap, clk-provider, bitops, and reset-controller support.
- Device tree binding constants from `dt-bindings/clock/qcom,gcc-ipq806x.h` and `dt-bindings/reset/qcom,gcc-ipq806x.h`.
- Local Qualcomm clock framework headers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-hfpll.h`, and `reset.h`.

It also relies on external board clock providers named `"cxo_board"` and `"pxo_board"`, and on DT/firmware compatibility data to distinguish IPQ8064 from IPQ8065 NSS operating points. The child-device population step means this GCC node may also be the parent for subordinate platform devices that expect the controller to finish probing successfully.

## Integration Points
This file integrates with the wider kernel and platform in several important ways:

- The OF match table binds the driver to the GCC device tree node for IPQ806x hardware.
- Consumers obtain clocks via IDs defined in the `dt-bindings` clock header and backed by `gcc_ipq806x_clks[]`.
- Reset consumers use the IDs defined in `gcc_ipq806x_resets[]`.
- Board clocks are explicitly registered in probe so the rest of the clock tree can use `"cxo"` and `"pxo"` as named parents.
- The probe-time SoC check changes the NSS/UBI32 rate table selection, so integration depends on correct machine compatibility strings rather than just the GCC node compatible.
- `of_platform_populate()` makes this driver part of device instantiation flow, not just clock registration. A GCC probe failure can therefore block both clock access and child device creation under the node.

Representative functional groupings in the file make the integration surface clear:

- GSBI UART/QUP clock trees for serial and I2C/SPI-style peripherals.
- SDC, TSIF, SATA, PCIe, and USB reference/master/UTMI trees for storage and I/O.
- GMAC core clocks, NSS TCM, and UBI32 core clocks for networking/data-plane hardware.
- CE5 clocks for crypto/engine acceleration.

## Risks
- The probe flow mixes registration and direct hardware writes. If `qcom_cc_probe()` succeeds but a later `regmap` retrieval or programming step fails, the controller can be partially registered while bring-up remains incomplete.
- SoC-specific NSS rate selection is driven by `of_machine_is_compatible("qcom,ipq8065")` rather than a separate clock descriptor. Incorrect compatibility data would expose the wrong high-speed operating points to UBI32/NSS consumers.
- Dynamic RCG objects are more complex than simple RCGs because they use dual banks, staged M/N values, and bank mux selection. Small register-definition mistakes can cause intermittent or rate-switch-specific failures instead of obvious probe-time errors.
- Many branch clocks use `CLK_SET_RATE_PARENT`, so a consumer rate request can reprogram shared upstream generators and affect siblings.
- The driver depends on two board clocks being successfully registered before the main probe proceeds. A missing board clock provider is a hard failure path.
- The reset map is large and low-level. As with other GCC drivers, a wrong reset ID or bit mapping could reset unrelated hardware fabric segments.

## Test And Build Signals
Build signals visible in the file:

- The driver is structured as a normal platform driver with `core_initcall`, `module_exit`, and `MODULE_ALIAS("platform:gcc-ipq806x")`.
- The regmap configuration is compact compared with IPQ6018 (`max_register = 0x3e40`), matching the older controller layout.
- Successful build requires the older Qualcomm clock types used here, especially `clk_hfpll` and `clk_dyn_rcg`, plus synchronized clock/reset binding headers.

Runtime/test signals visible in the file:

- There are no in-file tests, assertions, or debug hooks.
- Probe success depends on board clock registration, Qualcomm GCC registration, regmap availability, and successful child-node population.
- Good integration signals would include successful clock lookup for major consumers, correct GMAC/NSS rate programming on both IPQ8064 and IPQ8065 systems, functioning PCIe/SATA/USB reference clocks, and absence of regressions in peripherals whose clocks are exported through the large `gcc_ipq806x_clks[]` table.
