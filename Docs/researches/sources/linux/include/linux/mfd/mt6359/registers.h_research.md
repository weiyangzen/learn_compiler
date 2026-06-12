# Research: sources/linux/include/linux/mfd/mt6359/registers.h

## Purpose

This header is the MT6359 PMIC register and regulator-field map. It provides symbolic offsets for PMIC identification, top-level interrupt handling, RTC, battery and housekeeping blocks, buck regulators, LDO regulators, audio interrupts, and many regulator enable/status/voltage-selection fields used by downstream regulator descriptors.

## Important APIs/Data Structures

The file defines `MT6359_*` macros. The first section gives raw register offsets such as `MT6359_SWCID`, `MT6359_TOPSTATUS`, `MT6359_TOP_INT_STATUS0`, `MT6359_RTC_*`, `MT6359_PSC_TOP_INT_*`, `MT6359_BM_TOP_INT_*`, `MT6359_BUCK_*`, `MT6359_LDO_*`, `MT6359_*_ANA_CON0`, and `MT6359_AUD_TOP_INT_*`.

The second section defines regulator descriptor helpers: address, mask, and shift macros such as `MT6359_RG_BUCK_VCORE_VOSEL_ADDR`, `MT6359_DA_VSRAM_PROC1_VOSEL_MASK`, `MT6359_RG_LDO_VSIM1_EN_SHIFT`, and `MT6359_RG_VCN33_1_VOSEL_SHIFT`. These macros abstract the actual register addresses for enable bits, monitor bits, low-power modes, and voltage selectors.

## Control Flow

The header has no runtime control flow. It supports control flow in users by separating raw hardware addresses from logical field definitions. Regulator code can use the `RG_*` and `DA_*` macros to enable a rail, read hardware enable state, configure low-power mode, or set voltage without embedding raw offsets. IRQ code uses the top interrupt register constants together with `mt6359/core.h`.

## Dependencies

The header is self-contained but semantically depends on the common Linux regmap and regulator frameworks to apply masks and shifts. It is tightly coupled to `mt6359/core.h` for interrupt-group register names and to board/device-tree data that decides which MT6359 rails and child devices are present.

## Integration Points

Regulator drivers are the largest integration point because this file contains both the control registers and the field metadata needed for descriptors. RTC and IRQ child drivers use `MT6359_RTC_*` and `MT6359_*_TOP_INT_*` respectively. Battery, charger, fuel-gauge, audio, and accessory detection code use the matching block offsets through the shared PMIC regmap exposed by the MFD parent.

## Risks

This file mixes raw register offsets with logical regulator-field macros, so an incorrect alias can affect every descriptor that uses it. A wrong mask or shift can silently set a valid register to the wrong voltage or enable bit. MT6359 is close to MT6359P but not register-identical; using this header for MT6359P-specific fields would be risky. Some spacing and naming irregularities are part of the source and should be preserved unless all consumers are checked.

## Test/Build Signals

Build signals include successful compilation of MT6359 MFD, IRQ, RTC, and regulator users with no missing field macros. Runtime signals include correct chip identification, interrupt delivery, RTC operation, regulator enable/disable, voltage setting, and monitor reads. Regulator validation should cover both `RG_*` programmed values and `DA_*` hardware status reads for representative buck and LDO rails.
