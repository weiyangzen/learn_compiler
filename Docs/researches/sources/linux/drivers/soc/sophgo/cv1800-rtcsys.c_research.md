# Research: sources/linux/drivers/soc/sophgo/cv1800-rtcsys.c

## Purpose
This file implements a minimal MFD parent driver for the Sophgo CV1800 RTC subsystem. It exposes the RTC function as a child device and forwards the named alarm IRQ resource to that child.

## Important APIs/data structures
`cv1800_rtcsys_irq_resources` holds the child IRQ resource named `alarm`. `cv1800_rtcsys_subdev` describes one MFD cell named `cv1800b-rtc`. `cv1800_rtcsys_probe()` is the platform probe function, and `cv1800_rtcsys_of_match` matches `sophgo,cv1800b-rtc`.

## Control flow
When a matching platform device probes, the driver resolves the `alarm` IRQ with `platform_get_irq_byname()`, patches the MFD resource start/end values, and calls `devm_mfd_add_devices()` to create the RTC child device. `module_platform_driver()` supplies module init/exit boilerplate.

## Dependencies
The driver depends on platform device probing, OF matching, Linux MFD core, and a devicetree node that supplies an IRQ named `alarm`.

## Integration points
The child device named `cv1800b-rtc` is consumed by the RTC driver for the actual RTC functionality. The parent compatible doubles as the RTCSYS binding entry point.

## Risks
The static IRQ resource is modified at probe time; that is acceptable for a single matched device but would be fragile if multiple instances were possible. Missing or differently named IRQs abort probing. The driver does not map registers itself, so children must obtain any needed resources through their own binding path or parent infrastructure.

## Test/build signals
Build coverage comes from `CONFIG_SOPHGO_CV1800_RTCSYS`. Runtime validation is a successful parent probe, child `cv1800b-rtc` creation, and a working alarm interrupt path without `platform_get_irq_byname()` errors.
