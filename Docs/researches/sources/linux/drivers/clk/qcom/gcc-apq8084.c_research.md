# Research: sources/linux/drivers/clk/qcom/gcc-apq8084.c

## Purpose
This file implements the Global Clock Controller for the APQ8084 SoC. It registers the SoC-wide PLLs, root clock generators, branch clocks, reset lines, and a small set of GDSCs needed by interconnect, BLSP, storage, PCIe, SATA, USB, TSIF, CE, and miscellaneous peripheral blocks.

## Important APIs/Data Structures
- `gpll0`, `gpll1`, and `gpll4` are `struct clk_pll` sources clocked from the board XO, with matching `gpll*_vote` `struct clk_regmap` entries used as vote-controlled shared parents.
- Parent description arrays such as `gcc_xo_gpll0_map`, `gcc_xo_gpll0_gpll4_map`, `gcc_xo_pcie_map`, and `gcc_xo_sata_*_map` define mux selector encodings for the many RCGs.
- Large sets of `struct clk_rcg2` objects model programmable roots for BLSP QUP/UART clocks, UFS, USB3, HSIC, SDCC, SATA, TSIF, PCIe, PDM, and CE engines.
- `struct clk_branch` objects expose the gated bus and functional clocks consumed by the rest of the SoC.
- `gcc_apq8084_clocks[]` is the exported clock registry. It includes both source clocks and the final branch clocks, making the file the central index of APQ8084 clock IDs.
- `usb_hs_hsic_gdsc`, `pcie0_gdsc`, `pcie1_gdsc`, and `usb30_gdsc` model power domains managed alongside the clocks.
- `gcc_apq8084_resets[]` supplies reset map entries for the peripheral blocks managed by this controller.
- `gcc_apq8084_desc` binds together clocks, resets, GDSCs, and regmap configuration for the common Qualcomm registration helper.

## Control Flow
Most of the file is a static hardware description. During probe, `gcc_apq8084_probe()` first registers the fixed 19.2 MHz board XO with `qcom_cc_register_board_clk(dev, "xo_board", "xo", 19200000)`. It then registers the standard sleep clock with `qcom_cc_register_sleep_clk()`. Only after those two foundational parents are available does it call `qcom_cc_probe()` to map the controller and register the descriptor contents.

Once registered, the common clock framework uses the static topology declared in this file. PLL vote clocks act as reusable parents. RCGs apply the frequency tables and parent maps for each peripheral source clock. Branch clocks gate those sources into the final clock outputs required by device drivers. GDSCs are registered in parallel so drivers for PCIe and USB-related blocks can coordinate both power and clock enablement through the same GCC provider.

## Dependencies
- Linux common clock, regmap, reset-controller, platform driver, and device-tree subsystems.
- Qualcomm helper headers `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree bindings from `dt-bindings/clock/qcom,gcc-apq8084.h` and `dt-bindings/reset/qcom,gcc-apq8084.h`.
- Board DT or platform code must provide the MMIO region and allow registration of the `"xo"` and sleep clocks used as root parents.

## Integration Points
- Instantiated from the DT compatible `qcom,gcc-apq8084`.
- Provides clock IDs for a wide range of APQ8084 consumers: BLSP serial blocks, UFS, SATA, SDCC, TSIF, CE engines, PCIe controllers, USB2/USB3/HSIC, PDM, and system/interconnect fabric clients.
- Exposes reset lines and GDSCs, so peripheral drivers can share one provider for clocks, resets, and selected power domains.
- The board XO and sleep clocks registered in probe are important cross-driver integration points; many child clocks ultimately depend on those names.
- Because the file exports both source and branch clocks, downstream consumers may rely on either fully managed branch clocks or upstream source clocks depending on DT binding conventions.

## Risks
- The driver is large and repetitive, covering many peripheral families with similar RCG/branch patterns; copy/paste errors in offsets, halt registers, or parent selection are a realistic maintenance risk.
- Probe fails early if the board XO or sleep clock cannot be registered, so platform integration errors prevent the entire GCC provider from coming up.
- The driver uses older-style explicit init/exit registration with `core_initcall()`, which means probe timing is intentional; changing that ordering could affect early boot consumers.
- Shared PLL vote clocks mean rate and enable interactions can span many consumers. Incorrect parenting or missing `CLK_SET_RATE_PARENT` flags can create subtle cross-device rate issues.
- No file-local runtime validation checks that hardware actually accepts the programmed tables; misdescribed rates typically surface only when a peripheral driver starts using the clock.

## Test/Build Signals
- Build is gated by the APQ8084 GCC kernel configuration and inclusion of this source in the Qualcomm clock driver set.
- `core_initcall(gcc_apq8084_init)` signals that the driver is expected to register early in boot rather than as a purely loadable late module.
- A healthy probe path requires successful board XO registration, sleep clock registration, MMIO mapping, and `qcom_cc_probe()` completion.
- Presence of four GDSCs in the descriptor is a useful functional signal: PCIe and USB domain consumers should be able to acquire both clocks and power domains from this provider.
- The file does not include self-tests. Validation comes from successful binding plus working serial, storage, PCIe, and USB peripherals at their expected rates.
