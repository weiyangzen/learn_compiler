# Research: sources/linux/drivers/misc/uacce/Kconfig

## Purpose
This Kconfig file defines the `UACCE` configuration option for the Accelerator Framework for User Land. It controls whether the user-space accelerator access framework is built.

## Important APIs/Data Structures
The option is `config UACCE`, a tristate symbol titled `"Accelerator Framework for User Land"`. It depends on `IOMMU_API`. The help text points users to `include/uapi/misc/uacce/uacce.h` and `Documentation/misc-devices/uacce.rst`.

## Control Flow
There is no runtime control flow. At configuration time, enabling `UACCE` as built-in or module allows the Makefile in this directory to build `uacce.o`.

## Dependencies
The only explicit dependency is `IOMMU_API`, matching `uacce.c` use of IOMMU SVA/PASID APIs. User-visible behavior also depends on drivers that allocate and register `struct uacce_device` instances.

## Integration Points
The symbol feeds `sources/linux/drivers/misc/uacce/Makefile` through `obj-$(CONFIG_UACCE) += uacce.o`. External accelerator drivers integrate by depending on or selecting this framework and by using the UACCE kernel APIs.

## Risks
The help text says to choose `N` if unsure, which is appropriate because UACCE exposes hardware queues to user space. Enabling it without IOMMU SVA-capable hardware or provider drivers has little runtime value.

## Test/Build Signals
Configuration tests should verify `UACCE` is hidden when `IOMMU_API` is unavailable and that `=m` produces a `uacce` module while `=y` links it built-in. Build validation pairs this file with the Makefile and `uacce.c`.
