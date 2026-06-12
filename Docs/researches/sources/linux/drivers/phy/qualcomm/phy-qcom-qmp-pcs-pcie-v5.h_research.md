# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5.h

## Purpose

This header defines QMP V5 PCIe PCS offsets used by PCIe PHY initialization tables. It covers power state, endpoint reference-clock drive, L1 substate wake timing, internal aux clock, oscillator detection, equalization, and preset P10 registers.

## Important APIs/Data Structures

The `QPHY_V5_PCS_PCIE_*` macros include `POWER_STATE_CONFIG2`, `POWER_STATE_CONFIG4`, `ENDPOINT_REFCLK_DRIVE`, L1P1/L1P2 wake delay low/high registers, `INT_AUX_CLK_CONFIG1`, oscillator-detection configuration and action registers, `EQ_CONFIG1`, `EQ_CONFIG2`, and `PRESET_P10_PRE/POST`.

## Control Flow

There is no executable control flow. In `phy-qcom-qmp-pcie.c`, V5 macros are used in PCS_MISC init tables and written during `qmp_pcie_init_registers()` after the base and optional RC/EP table set are selected.

## Dependencies

The header is self-contained, but it depends semantically on a driver mapping the proper V5 PCIe PCS window. It is directly included by the listed PCIe driver.

## Integration Points

The macros integrate with V5-style PCIe PHY configs in the table-driven QMP driver. They support per-compatible tuning for PCIe low-power timing, endpoint clock behavior, and equalization presets.

## Risks

Register names overlap with V4 and V5.20 headers but offsets differ. Using the wrong generation header in a table can produce a build that compiles and writes valid-looking offsets, yet fails link training or breaks L1 wake timing on hardware.

## Test/Build Signals

Build signal is successful resolution of V5 table entries. Runtime signal is successful PCS startup, expected endpoint reference-clock behavior, and stable link operation across normal training and low-power transitions.
