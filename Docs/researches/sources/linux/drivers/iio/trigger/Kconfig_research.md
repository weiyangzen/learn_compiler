# Research: sources/linux/drivers/iio/trigger/Kconfig

## Purpose
This Kconfig file defines standalone IIO trigger drivers: hrtimer, generic interrupt, STM32 low-power timer, STM32 timer, tight-loop software trigger, and sysfs trigger.

## Important APIs/Data Structures
- `CONFIG_IIO_HRTIMER_TRIGGER` and `CONFIG_IIO_TIGHTLOOP_TRIGGER` depend on `IIO_SW_TRIGGER`.
- `CONFIG_IIO_INTERRUPT_TRIGGER` builds a generic platform IRQ-backed trigger.
- `CONFIG_IIO_STM32_LPTIMER_TRIGGER` depends on `MFD_STM32_LPTIMER` or `COMPILE_TEST`.
- `CONFIG_IIO_STM32_TIMER_TRIGGER` depends on STM32 architecture/timer MFD support or `COMPILE_TEST`.
- `CONFIG_IIO_SYSFS_TRIGGER` depends on `SYSFS` and selects `IRQ_WORK`.

## Control Flow
There is no runtime control flow. Configuration choices select which trigger object files are built by the directory Makefile.

## Dependencies
The file depends on the IIO core menu hierarchy. Individual entries declare dependencies on software trigger support, STM32 MFD drivers, sysfs, IRQ work, or compile-test infrastructure.

## Integration Points
Each symbol maps to one object in `drivers/iio/trigger/Makefile` and to a module name mentioned in help text. These triggers are later selected by IIO devices through the trigger framework.

## Risks
Incorrect dependencies can expose drivers without required framework APIs or hide useful compile-test coverage. Help text module names must stay synchronized with Makefile object names. The sysfs trigger selects IRQ work because the implementation queues trigger polls from sysfs writes.

## Test/Build Signals
Build each symbol as `m` and `y`, especially under `COMPILE_TEST` for STM32 triggers. Menuconfig visibility should match dependency expectations, and module names should correspond to generated `.ko` files.
