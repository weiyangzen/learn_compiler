# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v3.h

## Purpose

This header defines QMP V3 PCS_MISC offsets used for miscellaneous PCS controls, especially clamp control, oscillator detection configuration, and PCIe internal auxiliary clock configuration.

## Important APIs/Data Structures

It exports offset macros for `CLAMP_ENABLE`, `OSC_DTCT_CONFIG2`, `PCIE_INT_AUX_CLK_CONFIG1`, and several mode-2 oscillator-detection configuration registers. There are no data structures; each `QPHY_V3_PCS_MISC_*` macro is a register offset relative to a V3 PCS_MISC base.

## Control Flow

No control flow exists in this header. In the listed PCIe driver, this header is included and its macros are used in V3 PCS_MISC init tables, which are later written by `qmp_pcie_init_registers()` through the generic QMP table-configuration helpers.

## Dependencies

The header is self-contained, but meaningful use depends on a driver that maps the PCS_MISC resource and applies values through MMIO writes. Within the listed set, `phy-qcom-qmp-pcie.c` is that direct consumer.

## Integration Points

The primary integration point is V3 PCIe PHY initialization, where PCS_MISC oscillator-detection and internal aux-clock values supplement SerDes/TX/RX/PCS programming. The separate PCS_MISC namespace keeps these offsets distinct from main PCS offsets in `phy-qcom-qmp.h`.

## Risks

The offsets are V3-specific. Using them with V4 or later PCS_MISC layouts would program unrelated registers. Because oscillator-detection settings affect low-power and wake behavior, wrong values can cause link training or resume failures that are hard to diagnose from probe logs alone.

## Test/Build Signals

Build signal is successful compilation of PCIe init tables that reference these macros. Runtime signal is successful PHY initialization and stable PCIe low-power transitions on V3 hardware using the PCS_MISC table.
