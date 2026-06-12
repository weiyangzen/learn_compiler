# Research: sources/linux/drivers/phy/phy-airoha-pcie.c

## Purpose
This driver initializes and tears down the Airoha EN7581 PCIe PHY. It performs a detailed hardware programming sequence across CSR 2L, PMA lane 0, PMA lane 1, Tx/Rx detection timing, and Rx AEQ training register windows, then exposes the result as a generic PHY provider.

## Important APIs/Data Structures
`struct airoha_pcie_phy` stores the device, generic PHY, and six mapped register windows: `csr_2l`, `pma0`, `pma1`, `p0_xr_dtime`, `p1_xr_dtime`, and `rx_aeq`. `enum airoha_pcie_port_gen` represents PCIe Gen1, Gen2, and Gen3 tuning paths. Helper functions wrap read-modify-write operations and field updates, including a compile-time constant-mask check in `airoha_phy_update_field()`.

The generic PHY operations are `airoha_pcie_phy_init()` and `airoha_pcie_phy_exit()`.

## Control Flow
Probe allocates state, maps all named MMIO resources, creates one generic PHY, stores driver data, and registers an OF provider with `of_phy_simple_xlate` for `airoha,en7581-pcie-phy`.

Initialization writes Tx/Rx detection and Rx AEQ timing, enables FLL K-flow loading, applies default lane and clock output setup, asserts initial resets, configures RX basics, programs JCPLL and TXPLL, enables JCPLL spread-spectrum clocking, tunes signal detection for both lanes, enables RX flow, programs phase-recovery and TX flow, applies RX mode values, runs K-flow calibration for Gen3 and Gen2 on both lanes, toggles CDR power, and waits `PHY_HW_INIT_TIME_MS` before returning. Exit clears PMA reset bits and disables JCPLL SSC bits.

## Dependencies
The driver depends on MMIO accessors, bitfield helpers, delays, platform device APIs, OF matching, generic PHY infrastructure, and the local `phy-airoha-pcie-regs.h` register definitions.

## Integration Points
The device-tree compatible is `airoha,en7581-pcie-phy`. The driver requires platform resources named `csr-2l`, `pma0`, `pma1`, `p0-xr-dtime`, `p1-xr-dtime`, and `rx-aeq`. Consumers integrate through the generic PHY framework and trigger initialization via `phy_init()` and teardown via `phy_exit()`.

## Risks
The initialization sequence is long, order-dependent, and filled with hardware-specific constants; reordering or simplifying steps can break PCIe link training. Calibration loops poll analog frequency-lock state with fixed attempts and delays but do not return errors if lock never appears. Exit clears selected state but does not fully reverse every initialization write, so suspend/resume correctness relies on consumers calling init again as the comment states.

## Test/Build Signals
Build signals include successful compilation with the local register header and generic PHY support. Runtime signals include all MMIO resources mapping, provider registration, successful completion of `phy_init()`, stable PCIe link training after the 30 ms hardware init delay, and correct reinitialization after suspend/resume cycles.
