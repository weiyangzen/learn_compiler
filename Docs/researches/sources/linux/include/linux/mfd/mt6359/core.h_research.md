# Research: sources/linux/include/linux/mfd/mt6359/core.h

## Purpose

This header defines the MT6359 PMIC interrupt numbering and top-level interrupt block layout. It is the MT6359 counterpart to the MT6358 IRQ topology and lets common MediaTek PMIC IRQ code translate top-level status bits into Linux IRQ events.

## Important APIs/Data Structures

`enum mt6359_irq_top_status_shift` assigns top interrupt status positions for BUCK, LDO, PSC, SCK, BM, HK, AUD, and MISC. Notably `MT6359_AUD_TOP` is explicitly assigned to bit 7, leaving the preceding sequence aligned with the hardware layout.

`enum mt6359_irq_numbers` defines hardware IRQ IDs for regulator over-current events, power/home keys, charger detection, RTC, fuel gauge, battery and thermal events, audio, accessory detection, and SPI command alert. `MT6359_IRQ_*_BASE` and `MT6359_IRQ_*_BITS` macros derive group ranges. `MT6359_TOP_GEN(sp)` creates an IRQ-top initializer from a group name by combining IRQ range data with `MT6359_*_TOP_INT_CON0`, `MT6359_*_TOP_INT_STATUS0`, and `MT6359_*_TOP` constants.

## Control Flow

There is no executable logic in the header. The intended control path is in the PMIC IRQ driver: inspect the top interrupt status register, identify asserted groups from `mt6359_irq_top_status_shift`, read the relevant group status registers, apply masks, and dispatch child IRQs by the enum values. `MT6359_TOP_GEN` ensures each group's enable and status register offsets are initialized consistently.

## Dependencies

The macro depends on `MTK_PMIC_REG_WIDTH`, the shared `struct irq_top_t` shape used by the MediaTek PMIC IRQ code, and register constants from `mt6359/registers.h`. It also assumes the including file has normal kernel type definitions available. The header itself includes no other files.

## Integration Points

This file integrates MT6359 into the common `mt6397_chip` MFD model and the `mt6358_irq_init`-style MediaTek PMIC IRQ implementation. Child devices for regulators, keys, charger detection, RTC, fuel gauge, audio, and accessory detection rely on stable IRQ numbering. The group and bit-count macros are also the bridge between raw PMIC status registers and Linux IRQ domain allocation.

## Risks

Sparse IRQ numbering is easy to mishandle. For example, some enum values skip numbers to match hardware bit positions, and the derived bit counts intentionally include those holes. The misspelled `MT6359_IRQ_BATON_BAT_OU` is part of the exposed symbol set and should not be casually renamed without checking users. Any mismatch between `MT6359_TOP_GEN` and register-map macro names causes compile failures; any wrong group bounds can cause missed interrupts or reads beyond the intended register bank.

## Test/Build Signals

Compile-time validation should include all top groups expanding through `MT6359_TOP_GEN` with the register header included. Runtime signals include successful IRQ domain setup, working key/RTC/audio/accessory interrupts, and stable masking/unmasking across sparse groups. Regression tests or hardware traces should verify that LDO and BM multi-register groups use the correct number of status registers.
