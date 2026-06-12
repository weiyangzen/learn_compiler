# Research: sources/linux/drivers/clk/qcom/gcc-sdx55.c

## Purpose

This file implements the Qualcomm GCC driver for the SDX55 platform. It describes the modem-oriented clock tree roots, programmable clock generators, branch gates, resets, and power domains required for BLSP serial blocks, CPU support clocks, Ethernet MAC, PCIe, SDCC, PDM, and USB3.

## Important APIs and Data Structures

- `struct pll_vco lucid_vco[]` defines the valid VCO range shared by the LUCID-type PLLs in this file.
- `struct clk_alpha_pll` objects `gpll0`, `gpll4`, and `gpll5` provide the main PLL sources. `gpll0_out_even` and `gpll4_out_even` are derived by `struct clk_alpha_pll_postdiv` using a shared even-divider table.
- `parent_map` and `clk_parent_data` arrays capture mux options such as `bi_tcxo`, `sleep_clk`, GPLL0 main/even, GPLL4 even, and GPLL5 main. Separate `_ao` parent data exists where always-on XO input is needed.
- `struct freq_tbl` and `struct clk_rcg2` model rate-programmable roots for QUP I2C/SPI, UARTs, CPUSS support, EMAC/PTP, GP clocks, PCIe PHY support, PDM, SDCC, and USB clocks.
- `struct clk_branch` objects gate the exported leaf clocks used by peripheral drivers.
- `struct gdsc` entries (`usb30_gdsc`, `pcie_gdsc`, `emac_gdsc`) expose the controller's managed power domains.
- `gcc_sdx55_clocks[]`, `gcc_sdx55_resets[]`, and `gcc_sdx55_gdscs[]` are collected into `gcc_sdx55_desc`, the descriptor consumed by the common probe path.
- Probe relies on `qcom_cc_map()`, `qcom_branch_set_clk_en()`, `regmap_update_bits()`, and `qcom_cc_really_probe()`.

## Control Flow

`subsys_initcall(gcc_sdx55_init)` registers the platform driver relatively late in subsystem bring-up. When a `qcom,gcc-sdx55` device is matched, `gcc_sdx55_probe()`:

1. Maps the controller registers through `qcom_cc_map()`.
2. Marks selected CPU interconnect clocks as always on by enabling the branch at `0x6d008` and setting bits 21 and 22 in the same register block.
3. Calls `qcom_cc_really_probe()` to register the clocks, resets, and GDSCs from `gcc_sdx55_desc`.

Like the other GCC drivers, nearly all behavior is encoded in static tables, with probe only handling the platform-specific pre-registration writes.

## Dependencies

- Linux common clock interfaces from `clk-provider.h` and Qualcomm helper headers `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, and `clk-regmap.h`.
- Power-domain and reset support from `gdsc.h` and `reset.h`.
- Regmap support for MMIO access.
- DT binding definitions from `dt-bindings/clock/qcom,gcc-sdx55.h`.

## Integration Points

- Device tree integration is a single compatible string: `qcom,gcc-sdx55`.
- Peripheral consumers use the exported clock/reset IDs for BLSP, EMAC, PCIe, SDCC, PDM, and USB blocks.
- The GDSC table ties this clock controller to USB3, PCIe, and Ethernet power management.
- The explicit always-on clock setup in probe is an integration contract with the CPU/interconnect side of the platform, not just with peripheral drivers.

## Risks

- The always-on writes in probe are intentionally policy-setting. If the register or bits are wrong, the system can fail in hard-to-debug ways through CPU/interconnect instability or unnecessary power usage.
- The file contains many mux/rate tables with mixed parent types and fractional divider entries; invalid combinations may compile cleanly but misclock devices at runtime.
- SDX55 has no variant split in this file, so any future stepping differences would need code changes instead of descriptor selection like SDM845.
- Power domains for USB3, PCIe, and EMAC are defined locally; mismatched GDSC offsets or semantics would affect subsystem bring-up beyond pure clock registration.

## Test and Build Signals

- Build success depends on the Qualcomm clock helper headers and the SDX55 clock binding header compiling together cleanly.
- Runtime success is whether the platform driver binds through `subsys_initcall`, the always-on branch writes succeed, and `qcom_cc_really_probe()` registers the descriptor without error.
- The file contains no unit tests or self-checks. Practical validation is platform boot plus exercising UART/SPI/I2C, Ethernet, PCIe, SDCC, and USB3 functionality.
- Module metadata is minimal but present (`MODULE_DESCRIPTION`, `MODULE_LICENSE`), consistent with a platform clock driver expected to be validated through system integration rather than standalone tests.
