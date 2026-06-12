# Research: sources/linux/drivers/leds/flash/Makefile

## Purpose
This Kbuild fragment maps flash LED Kconfig symbols to object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_LEDS_AAT1290) += leds-aat1290.o`
- `obj-$(CONFIG_LEDS_AS3645A) += leds-as3645a.o`
- `obj-$(CONFIG_LEDS_KTD2692) += leds-ktd2692.o`
- `obj-$(CONFIG_LEDS_LM3601X) += leds-lm3601x.o`
- `obj-$(CONFIG_LEDS_MAX77693) += leds-max77693.o`
- `obj-$(CONFIG_LEDS_MT6360) += leds-mt6360.o`
- `obj-$(CONFIG_LEDS_MT6370_FLASH) += leds-mt6370-flash.o`
- `obj-$(CONFIG_LEDS_QCOM_FLASH) += leds-qcom-flash.o`
- `obj-$(CONFIG_LEDS_RT4505) += leds-rt4505.o`
- `obj-$(CONFIG_LEDS_RT8515) += leds-rt8515.o`
- `obj-$(CONFIG_LEDS_SGM3140) += leds-sgm3140.o`
- Additional entries cover `SY7802` and `TPS6131X`.

## Control Flow
The top-level LED Makefile descends into this directory when `CONFIG_LEDS_CLASS_FLASH` is enabled. Kbuild then builds objects according to each selected flash driver symbol.

## Dependencies
Functional dependencies are declared in `flash/Kconfig`; this file assumes those symbols are valid. It depends on the top-level Makefile gate to avoid entering the directory without LED flash class support.

## Integration Points
This file links flash driver configuration symbols to concrete C implementations. Those implementations register LED flash class devices and, when enabled, V4L2 flash subdevices.

## Risks
Symbol/object mismatches make drivers fail to build even when selectable. Ordering is not behaviorally important, but omissions break configuration-to-build integration.

## Test/Build Signals
Enabling each `CONFIG_LEDS_*` flash symbol should produce the matching object or module. A build with `CONFIG_LEDS_CLASS_FLASH=n` should not enter this subdirectory through the top-level gate.
