# Research: sources/linux/drivers/mmc/host/sdhci-of-arasan.c

## Purpose

This file implements the OF platform driver for Arasan SDHCI controllers and several licensee variants, including Rockchip RK3399, Intel LGM/Keem Bay, Axiado, Xilinx ZynqMP, Versal, and Versal Net eMMC. It bridges generic SDHCI behavior with vendor clock phase controls, optional PHYs, syscon core configuration, CQE, hardware reset, enhanced strobe, and suspend/resume.

## Important APIs and Data Structures

- `struct sdhci_arasan_soc_ctl_map` describes syscon fields for base clock, clock multiplier, and 64-bit support.
- `struct sdhci_arasan_clk_ops` and `struct sdhci_arasan_clk_data` provide exported `sdcardclk` and `sampleclk` clock providers, including phase-setting callbacks.
- `struct sdhci_arasan_data` stores host, clocks, optional PHY, CQE state, syscon state, internal PHY flags, and quirks.
- `struct sdhci_arasan_of_data` binds compatible-specific platform data, clock ops, syscon maps, and quirk bits.
- `sdhci_arasan_ops` and `sdhci_arasan_cqe_ops` are the main SDHCI operation tables.

## Control Flow

Probe selects compatible-specific data, initializes the SDHCI platform host, optionally maps `arasan,soc-ctl-syscon`, reads SDHCI OF properties, obtains and enables `clk_ahb` and `clk_xin`, optionally sets the input clock rate from `clock-frequency`, enables an optional `gate` clock, applies DT quirks, updates syscon clock multiplier/base-clock fields, registers optional clock providers for PHY consumers, installs ZynqMP tuning and quirks, parses clock phases, parses MMC OF properties, performs ZynqMP dynamic PM configuration when firmware supports it, initializes an external PHY for `arasan,sdhci-5.1`, enables CQE capabilities for that path, marks Versal Net as using internal PHY registers, and adds either a CQE or non-CQE host.

Clock changes are centralized in `sdhci_arasan_set_clock()`. It handles PHY power cycling rules, substitutes 19 MHz for broken 25 MHz default speed, applies input/output phase delays, controls internal PHY DLL/delay-chain mode for Versal Net, calls `sdhci_set_clock()`, waits for DLL readiness where needed, and optionally sleeps for controllers whose clock-stable bit is unreliable.

ZynqMP/Versal clock phase callbacks convert requested degrees into platform tap counts. ZynqMP uses firmware calls for tap delays and DLL reset, while Versal and Versal Net write controller or internal PHY registers directly. CQE support drains stale data before enabling CQE and routes interrupts through `cqhci_irq()`.

## Dependencies

The file depends on SDHCI platform and CQHCI helpers, OF and syscon/regmap, common clock framework, PHY framework, reset controls, Xilinx firmware APIs, delay/iopoll helpers, and MMC DT parsing. It expects `clk_ahb` and `clk_xin` clocks and optionally consumes `gate`, PHY, syscon, and clock-output DT properties.

## Integration Points

OF match data selects behavior for `rockchip,rk3399-sdhci-5.1`, Intel LGM/Keem Bay variants, `axiado,ax3000-sdhci-5.1-emmc`, generic `arasan,sdhci-*`, `xlnx,zynqmp-8.9a`, `xlnx,versal-8.9a`, and `xlnx,versal-net-emmc`. Device tree properties drive quirks such as forced card-detect testing, unstable clock-stable reporting, clock phase maps, CQE DCMD disabling, MIO bank handling, and optional clock providers.

## Risks

The file combines many SoC policies, so compatible mismatches can affect DMA width, CQE, phase taps, and PHY setup. Syscon updates are optional and warn but continue if a map exists without a regmap. PHY power-on at low identification clocks has special workaround sequencing; regressions can break card enumeration. ZynqMP firmware calls are conditional and can fail during dynamic configuration or tuning reset. CQE paths require careful host setup and cleanup symmetry. Card-detect stabilization waits before power-up can delay boot on faulty hardware.

## Test and Build Signals

There is no in-file KUnit test. Build coverage must include variants with and without CQHCI, PHY, syscon, reset, and Xilinx firmware support. Runtime signals include probe errors for missing clocks/PHY/syscon, clock-provider registration errors, tuning failures, PHY power errors, and CQE initialization failures. Useful hardware tests cover low-speed identification, SDR/DDR/HS200/HS400 phase programming, suspend/resume, CQE enablement, and DT combinations for each compatible family.
