# Research: sources/linux/arch/arm/common/locomo.c

## Purpose
This file is the core driver for Sharp’s LoCoMo companion chip on ARM handheld platforms. It provides interrupt handling, child-device enumeration on a custom local bus, suspend/resume state management, GPIO helpers, a software-driven DAC interface, and frontlight control.

## Important APIs/Data Structures
The central runtime structure is `struct locomo`, which stores the parent device, mapped register base, IRQ information, locking, and saved suspend state. Child-function metadata lives in `struct locomo_dev_info locomo_devices[]`, while child devices themselves are represented as `struct locomo_dev` instances registered on `locomo_bus_type`. Exported helper APIs include `locomo_gpio_set_dir()`, `locomo_gpio_read_level()`, `locomo_gpio_read_output()`, `locomo_gpio_write()`, `locomo_m62332_senddata()`, `locomo_frontlight_set()`, `locomo_driver_register()`, and `locomo_driver_unregister()`.

## Control Flow
Module initialization registers the custom `locomo-bus` and then the `platform_driver` named `locomo`. On probe, `locomo_probe()` fetches memory and IRQ resources and delegates to `__locomo_probe()`, which allocates `struct locomo`, maps one page of MMIO, initializes core LoCoMo registers, optionally configures the chained parent IRQ and four child IRQ lines, and registers one child device per entry in `locomo_devices[]`. IRQ handling is hierarchical: the parent IRQ enters `locomo_handler()`, which reads pending status and dispatches nested child IRQs, while `locomo_ack_irq()`, `locomo_mask_irq()`, and `locomo_unmask_irq()` manage controller bits for each child line. Power management uses `locomo_suspend()` to snapshot selected registers, shut down clocks and outputs, and `locomo_resume()` to restore those saved values and reinitialize keyboard-related state. Child drivers bind through `locomo_bus_type`, whose `.match` compares `devid` values and whose `.probe` and `.remove` call the child driver’s methods. The DAC path bit-bangs the M62332 serial protocol through LoCoMo GPIO-like DAC control bits using `locomo_m62332_sendbit()` and `locomo_m62332_senddata()`, while `locomo_frontlight_set()` combines a GPIO voltage control with frontlight register programming.

## Dependencies
The driver depends on platform resources, MMIO helpers from the LoCoMo headers, Linux IRQ core APIs, the platform bus, PM callbacks, and its custom bus/device abstractions defined in ARM/Sharp support headers. Timing-sensitive DAC code depends on `udelay()` accuracy and on the LoCoMo register semantics matching the hardcoded protocol sequence.

## Integration Points
This file is both a platform driver and a bus controller. It integrates upward with platform device registration, sideways with the IRQ subsystem and PM core, and downward with LoCoMo child devices that register via `locomo_driver_register()`. Board-specific subsystems such as keyboard, audio, LEDs, SPI, and frontlight are exposed as child devices or helper APIs through this core.

## Risks
The driver mixes several responsibilities in one file: bus enumeration, IRQ control, GPIO helpers, PM state handling, and timing-critical DAC bit-banging. That increases maintenance complexity and raises the cost of subtle locking or ordering bugs. The code is also old-style in places, with hardcoded register sequences, direct `printk()` warnings, and limited abstraction around child-device setup, so regressions may be difficult to test comprehensively without original hardware.

## Test/Build Signals
Build coverage comes from enabling `CONFIG_SHARP_LOCOMO` and compiling the platform and any child drivers. Real validation requires LoCoMo-backed hardware and should cover probe/remove, nested IRQ delivery, suspend/resume, GPIO operations, DAC writes, and frontlight adjustments.
