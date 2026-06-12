# Research: sources/linux/include/linux/mfd/wm8350/core.h

## Purpose
This header defines the WM8350 core MFD interface: top-level register addresses and bit fields, the shared `struct wm8350` chip object, platform initialization data, register I/O prototypes, regmap configuration export, and nested IRQ helper wrappers.

## Important APIs/Data Structures
`struct wm8350` is the central data structure. It stores `dev`, `regmap`, lock state, AUXADC mutex/completion, IRQ lock/base/masks, parent chip IRQ, and embedded child state for codec, GPIO, hwmon, PMIC, power, RTC, and watchdog. `struct wm8350_platform_data` supplies an init callback, IRQ polarity flag, IRQ base, and GPIO base. `struct wm8350_hwmon` stores the hwmon platform and class device.

Public functions include `wm8350_device_init`, `wm8350_clear_bits`, `wm8350_set_bits`, `wm8350_reg_read`, `wm8350_reg_write`, register lock/unlock, block read/write, `wm8350_irq_init`, and `wm8350_irq_exit`. Inline helpers wrap nested IRQ registration/free/mask/unmask around `irq_base`.

## Control Flow
The expected lifecycle is: bus code allocates/populates `struct wm8350`, calls `wm8350_device_init()` with parent IRQ and platform data, core setup initializes regmap-backed access and child devices, `wm8350_irq_init()` creates nested IRQs, child drivers use the helper APIs, then teardown calls the matching IRQ/device cleanup. Inline IRQ registration returns `-ENODEV` if no IRQ base was configured.

## Dependencies
The header includes Linux completion, errno, interrupt, mutex, regmap, and types headers. It includes WM8350 audio, GPIO, PMIC, RTC, supply, and watchdog headers so the embedded child structures are complete.

## Integration Points
It is the integration hub for WM8350 bus drivers, MFD child devices, regmap, Linux IRQ APIs, platform data, and subsystem drivers. Register definitions include system control, hibernate, interface control, power management, interrupt status/mask, override, DCDC/LDO status, and state-machine fields.

## Risks
Because child structures are embedded, included headers must remain consistent and lightweight. Nested IRQ helpers assume `irq_base` is valid before `free_irq`, `disable_irq`, or `enable_irq`; only registration checks for zero. Register locking is explicit through prototypes, so protected writes depend on callers using lock/unlock correctly.

## Test/Build Signals
Build signals include successful compilation of all WM8350 MFD children that include `core.h`. Runtime signals include regmap initialization, chip ID/revision reads, child platform-device creation, nested IRQ allocation and dispatch, successful masked register updates, and clean suspend/teardown without leaked IRQs.
