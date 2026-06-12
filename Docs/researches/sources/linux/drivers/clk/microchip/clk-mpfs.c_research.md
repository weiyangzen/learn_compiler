# Research: sources/linux/drivers/clk/microchip/clk-mpfs.c

## Purpose
This file implements the main PolarFire SoC MSS/core clock provider. It exposes the internal MSS PLL, its divided outputs, a set of configurable CPU/AXI/AHB/RTC reference clocks, and many peripheral gate clocks for the system interconnect and major devices.

## Important APIs/Data Structures
`struct mpfs_clock_data` owns the driver-wide regmap/MMIO state and onecell export table. The clock families are represented by `mpfs_msspll_hw_clock`, `mpfs_msspll_out_hw_clock`, `mpfs_cfg_hw_clock`, and `mpfs_periph_hw_clock`. Static tables define divider behavior (`mpfs_div_cpu_axi_table`, `mpfs_div_ahb_table`, `mpfs_div_rtcref_table`) and enumerate every exported PLL, config clock, and peripheral gate.

## Control Flow
Probe allocates the onecell container, then first tries `mpfs_clk_syscon_probe()` to attach to the modern syscon-based register layout; if that fails, it falls back to `mpfs_clk_old_format_probe()` for the older DT format with direct MMIO and reset-controller registration. After acquiring register access, it registers clocks in dependency order: internal MSS PLL root, MSS PLL outputs, configurable dividers, and finally peripheral gates. Successful completion ends with `devm_of_clk_add_hw_provider()`.

## Dependencies
The driver depends on the common clock framework, regmap, syscon, platform MMIO mapping, `microchip,mpfs-clock.h`, and SoC helpers from `soc/microchip/mpfs.h`. It uses a spinlock for shared MSS PLL output registers and a regmap-backed update model for config/peripheral clocks.

## Integration Points
DTS nodes with compatible `microchip,mpfs-clkcfg` bind this driver. The code exports IDs consumed by MPFS devices and flags several peripheral clocks as `CLK_IS_CRITICAL` because firmware, DDR, RTC, fabric interfaces, or board management reserve them. It also optionally registers a reset controller when using the old DT format, linking clock and reset management in one provider.

## Risks
Supporting two DT formats raises maintenance risk because any future register-model change must preserve both probe paths or deliberately retire one. Critical-clock annotations are also high stakes: removing or mislabeling them could hang the system or reset the FPGA fabric. The `regmap_update_bits()` call in config/peripheral paths assumes the register layout and masks are exact; any bit-shift mismatch silently affects shared control registers.

## Test/Build Signals
Build signals include successful compilation with `MFD_SYSCON`, `REGMAP_MMIO`, and the MPFS SoC headers. Runtime validation should verify probe success on both modern and legacy DT layouts, correct exposure of PLL/config/peripheral clocks, and preservation of critical clocks such as ENVM, MMUART0, DDRC, RTC, and FIC interfaces. Consumer device boot, fabric accessibility, and `clk_summary` outputs are the main practical checks.
