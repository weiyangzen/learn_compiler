# Research: sources/linux/include/linux/mfd/mt6358/registers.h

## Purpose

This header defines the MT6358 PMIC register offsets used by MFD child drivers and by the MT6358 IRQ topology. It is a compact register map for chip ID/status, top-level interrupt routing, RTC, power/status controls, battery monitor, housekeeping ADC, buck regulators, LDO regulators, and audio interrupt registers.

## Important APIs/Data Structures

The file exposes `MT6358_*` address macros only. Important constants include identification and top status (`MT6358_SWCID`, `MT6358_TOPSTATUS`, `MT6358_TOP_RST_MISC`), interrupt controller registers (`MT6358_MISC_TOP_INT_CON0`, `MT6358_TOP_INT_STATUS0`, `MT6358_*_TOP_INT_CON*`, `MT6358_*_TOP_INT_STATUS*`), RTC addresses from `MT6358_RTC_BBPU` through secure RTC registers, and regulator addresses for buck rails such as `MT6358_BUCK_VPROC11_CON0`, `MT6358_BUCK_VCORE_DBG*`, and LDO rails such as `MT6358_LDO_VXO22_CON*`, `MT6358_LDO_VSRAM_*`, `MT6358_LDO_VSIM*`, and `MT6358_V*_ANA_CON0`.

At the end of the file, several aliases map MT6366-style regulator names onto MT6358 registers, for example `MT6358_LDO_VM18_CON0` to `MT6358_LDO_VCAMA1_CON0` and `MT6358_VMDDR_ANA_CON0` to `MT6358_VCAMD_ANA_CON0`.

## Control Flow

There is no runtime control flow. Consumers use these offsets in register sequences: identify the chip, initialize top interrupts, access RTC counters and alarms, and program regulators by touching control, debug, ELR, and analog voltage-selection registers. The `*_TOP_INT_CON*` and `*_TOP_INT_STATUS*` names are designed to line up with the group metadata generated in `mt6358/core.h`.

## Dependencies

The header is self-contained. It is semantically coupled to `mt6358/core.h`, which token-pastes group names into register constants, and to the shared MT6397/MediaTek PMIC regmap infrastructure that performs actual reads and writes.

## Integration Points

IRQ initialization uses the top interrupt registers in this file via `MT6358_TOP_GEN`. RTC, regulator, charger/fuel-gauge, audio, and housekeeping drivers use these constants as their hardware ABI to the common PMIC regmap. The alias macros are integration points for drivers that support multiple related PMIC variants with shared regulator descriptor code.

## Risks

Register offsets are chip-specific; reusing MT6358 addresses for MT6359 or MT6359P would corrupt unrelated PMIC registers. Alias macros are convenient but can hide variant differences if a downstream driver assumes the aliased rails are electrically identical. Because the file has no field-width validation, consumers must apply correct masks and shifts elsewhere. Interrupt register naming must stay synchronized with `mt6358/core.h` or IRQ initialization will fail at build time.

## Test/Build Signals

Build signals include successful compilation of MT6358 MFD, IRQ, RTC, and regulator drivers with no missing macros. Runtime signals include chip ID/status reads through regmap, working top-level interrupt dispatch, RTC alarm behavior, and regulator enable/voltage operations matching the expected rails. Multi-variant regulator tests should verify that the alias macros are only used for compatible chips.
