# Research: sources/linux/drivers/phy/xilinx/phy-zynqmp.c

## Purpose
This file implements the Xilinx ZynqMP PS-GTR high-speed gigabit transceiver PHY driver. It manages four GT lanes for USB3, SGMII, SATA, DisplayPort, and experimental PCIe, configuring PLL reference clocks, lane protocol routing, protocol-specific register settings, debug status, and runtime suspend/resume state.

## Important APIs and Data Structures
`struct xpsgtr_dev` stores SERDES and SIOU MMIO bases, a mutex, four lane contexts, reference clocks, TX-termination workaround state, saved ICM registers, and saved lane registers. `struct xpsgtr_phy` describes one lane: generic PHY pointer, instance, lane id, protocol, skip-init flag, parent device, and selected refclk. `struct xpsgtr_ssc` maps reference-clock rates to PLL/SSC programming values. The generic PHY ops implement init, exit, power_on, and configure.

## Control Flow
Probe maps `serdes` and `siou` resources, gets optional `ref0` through `ref3` clocks, creates four generic PHYs, adds a debugfs `status` file per PHY, registers a custom OF PHY provider, enables runtime PM, and allocates saved-register storage. OF xlate expects four cells: lane, PHY type, instance, and refclk. It validates the lane, maps PHY type to ICM protocol, validates refclk, checks the interconnect matrix, and returns the lane PHY. PHY init enables the selected refclk, optionally runs the TX termination fix once, programs coarse-code limiting, configures PLL/SSC, sets the lane protocol, and applies DP/SATA/SGMII-specific setup. Power-on waits for PLL lock unless USB hibernation state says init can be skipped.

## Dependencies
The driver depends on generic PHY, clock framework, platform MMIO resources, runtime PM, debugfs seqfile helpers, OF matching, and `dt-bindings/phy/phy.h` PHY type IDs.

## Integration Points
Device-tree consumers reference this PHY provider with lane/protocol/instance/refclk cells. SATA integration also writes the SIOU SATA control register. DisplayPort consumers can call `.configure` with DP voltage/pre-emphasis options. Debugfs exposes lane, protocol, instance, refclk, rate, and PLL lock status for inspection.

## Risks
The ICM matrix validation only checks instances, not the selected protocol index explicitly in that loop, so correctness depends on prior protocol mapping and the fixed matrix shape. USB hibernation skip-init behavior depends on suspend/resume detecting unchanged ICM registers. PLL programming accepts reference rates only within about 100 ppm of table entries. The TX-termination fix is one-shot and silicon-property-gated. Probe calls `pm_runtime_resume_and_get()` but removal must balance runtime PM state correctly.

## Test and Build Signals
Build coverage comes from `CONFIG_PHY_XILINX_ZYNQMP`. Probe logs should catch missing MMIO resources and invalid clocks. Runtime tests should cover xlate validation for all supported lane/protocol combinations, PLL lock timeouts, DP configure writes, SATA lane selection, SGMII bus-width setup, debugfs status output, and suspend/resume preserving ICM and lane registers.
