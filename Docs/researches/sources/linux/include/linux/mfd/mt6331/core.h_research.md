# Research: sources/linux/include/linux/mfd/mt6331/core.h

## Purpose
This MT6331 core header defines PMIC IRQ numbers and derived grouping metadata for MT6331 interrupt-controller setup.

## Important APIs/Data Structures
`enum mt6331_irq_status_numbers` defines key, charger-detect, thermal, battery, RTC, audio, MAD, accessory-detection, and over-current IRQs. Derived macros `MT6331_IRQ_CON0_BASE`, `MT6331_IRQ_CON0_BITS`, `MT6331_IRQ_CON1_BASE`, and `MT6331_IRQ_CON1_BITS` describe interrupt-control register groups.

## Control Flow
The IRQ implementation uses group base and bit-count macros to generate or configure register-backed IRQ descriptors. Child drivers consume the resulting IRQ numbers for PMIC events.

## Dependencies
The header has no includes. It expects the MediaTek PMIC IRQ implementation and `mt6331/registers.h` to define the corresponding interrupt control/status registers.

## Integration Points
Integration points include MT6331 MFD IRQ initialization, key/input, charger, thermal, battery, RTC, audio/MAD, accessory-detection, and regulator over-current child drivers.

## Risks
`MT6331_IRQ_CON1_BITS` references `MT6331_IRQ_STATUS_VDFS11_OC`, while the enum defines `MT6331_IRQ_STATUS_VDVFS11_OC`; this typo-like mismatch is a compile-time risk if the macro is used. Group macros must remain aligned with hardware interrupt-control register layout.

## Test/Build Signals
Build signals are especially important here: any consumer of `MT6331_IRQ_CON1_BITS` should expose the `VDFS11`/`VDVFS11` spelling mismatch at compile time. Runtime signals include correct IRQ group sizing and delivery for both low-numbered events and over-current events starting at 16.
