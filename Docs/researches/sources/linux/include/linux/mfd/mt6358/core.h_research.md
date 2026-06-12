# Research: sources/linux/include/linux/mfd/mt6358/core.h

## Purpose

This header defines the MT6358 PMIC interrupt topology used by the MediaTek MFD core. It describes how hardware IRQ numbers are grouped into top-level interrupt blocks and provides a macro for constructing per-block interrupt metadata from the MT6358 register map.

## Important APIs/Data Structures

`struct irq_top_t` describes one top-level PMIC interrupt group: base hardware IRQ number, number of interrupt status registers, enable/status register offsets, bit shifts for those register banks, and the top-level status bit offset. `struct pmic_irq_data` describes the full PMIC IRQ layout: number of top groups, total IRQ count, the top interrupt status register, enable/cache bit arrays, and an array of `struct irq_top_t` records.

`enum mt6358_irq_top_status_shift` assigns top-status positions for BUCK, LDO, PSC, SCK, BM, HK, AUD, and MISC groups. `enum mt6358_irq_numbers` assigns stable hardware IRQ numbers for over-current, power key, RTC, fuel gauge, battery, audio, accessory-detect, and SPI command alert events. The `MT6358_IRQ_*_BASE` and `MT6358_IRQ_*_BITS` macros derive group ranges. `MT6358_TOP_GEN(sp)` creates an `irq_top_t` initializer for a group using register names from `mt6358/registers.h`.

## Control Flow

There is no executable control flow, but the header defines the control model used by the IRQ driver. The PMIC IRQ initializer walks top-level status bits, maps each asserted top group to its child status registers, applies cached enable masks, and dispatches Linux IRQs using the hardware IRQ numbers from `enum mt6358_irq_numbers`. `MT6358_TOP_GEN` centralizes the repeated mapping from group name to base IRQ and register offsets.

## Dependencies

This header relies on types supplied by normal kernel includes in the including C file, especially `bool`. `MT6358_TOP_GEN` depends on `MTK_PMIC_REG_WIDTH` and on register macros such as `MT6358_BUCK_TOP_INT_CON0`, `MT6358_BUCK_TOP_INT_STATUS0`, and `MT6358_BUCK_TOP`, which are expected from the MediaTek PMIC core/register headers. It has no direct `#include` lines.

## Integration Points

The key integration point is `mt6358_irq_init(struct mt6397_chip *chip)`, declared in `mt6397/core.h`, which can consume a `pmic_irq_data` instance built from this topology. Child drivers depend on the IRQ numbering remaining stable so regulator, power-key, RTC, fuel-gauge, audio, and accessory-detect events can be requested by the expected hardware interrupt IDs.

## Risks

The range math in `MT6358_IRQ_*_BITS` assumes each group's first and last enum values bound the real hardware bitmap. Sparse enum ranges make this easy to misread: gaps still reserve IRQ numbers and affect register counts. `MT6358_TOP_GEN` token-pastes register names, so any register rename or missing include turns into compile-time failures. The `en_reg_shift` and `sta_reg_shift` constants encode PMIC register-bank spacing; wrong values would cause the IRQ driver to program the wrong enable/status registers.

## Test/Build Signals

Compile-time signals include successful expansion of `MT6358_TOP_GEN` for all groups and no missing `MT6358_*` register macros. Runtime signals on hardware include successful IRQ domain creation, correct power-key and RTC interrupts, and no unhandled top-level interrupt storms. Focused tests should exercise enabling, masking, caching, and dispatch across groups with multiple status registers such as LDO and BM.
