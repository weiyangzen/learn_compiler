# Research: sources/linux/include/linux/mfd/mt6357/core.h

## Purpose
This MT6357 core header defines top-level interrupt status groups, hardware IRQ numbers, group base/size macros, and a generator macro for MediaTek PMIC IRQ top descriptors.

## Important APIs/Data Structures
`enum mt6357_irq_top_status_shift` defines top interrupt groups such as BUCK, LDO, PSC, SCK, BM, HK, XPP, AUD, and MISC. `enum mt6357_irq_numbers` defines detailed IRQs for buck and LDO over-current, power/home keys, charger detection, RTC, fuel-gauge, battery, AUXADC, audio/accessory detection, and SPI command alert. Base/bit macros describe each group, and `MT6357_TOP_GEN(sp)` expands into a top IRQ descriptor initializer using `MT6357_##sp##_TOP_INT_CON0` and status-register macros.

## Control Flow
The MFD IRQ implementation can invoke `MT6357_TOP_GEN()` per top group to build interrupt topology. Runtime IRQ handling reads top status, enables group interrupt registers, and maps group-local bits onto the linear `MT6357_IRQ_*` namespace.

## Dependencies
The header has no includes but relies on external definitions for `MTK_PMIC_REG_WIDTH` and register macros such as `MT6357_BUCK_TOP_INT_CON0`, `MT6357_BUCK_TOP_INT_STATUS0`, and group top offsets. Those are expected from the wider MediaTek PMIC implementation/register headers.

## Integration Points
Integration points include MT6357 MFD IRQ setup, regulator over-current reporting, power-key input, charger/power-supply, RTC, fuel-gauge/battery monitoring, AUXADC, audio/accessory detection, and SPI command alert handling.

## Risks
The descriptor generator macro depends on token pasting, so group names must exactly match register macro prefixes. Group bit counts use arithmetic from base and terminal IRQ values; any enum renumbering changes descriptor sizing. The `XPP_TOP` group exists in the top-status enum but has no base/bit macros in this header, so users must only instantiate supported groups.

## Test/Build Signals
Build signals are successful compilation of MT6357 IRQ descriptor tables, especially macro expansion for each generated group. Runtime signals include top interrupt status bits routing to the expected group, correct per-group register counts from `MTK_PMIC_REG_WIDTH`, and delivery of key, charger, RTC, regulator, battery, audio, and SPI alert IRQs.
